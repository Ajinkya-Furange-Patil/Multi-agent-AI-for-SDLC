# 10 — Execution and Security Architecture

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-10` |
| **Version** | `1.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `Architecture.jpeg`, `Workflow.jpeg`, `Report SPI-1.pdf` (§6.5, §10.4, p. 14) |
| **Primary Owner** | Furange Ajinkya Nitesh (Roll No. 2413) & Gupta Vaiza Babulal (Roll No. 2528) |

---

## 1. Security & Execution Philosophy

Executing LLM-generated code poses substantial reliability and security risks: hallucinated shell commands, infinite recursion or fork bombs, unbounded memory allocation, unauthorized filesystem reads/writes, and accidental exposure of API credentials.

To eliminate host-level blast radius while preserving high performance on standard 8–16 GB RAM workstations, the platform separates **orchestration intelligence (Python)** from **execution containment (Rust + Docker)**:

1. **Zero Direct Host Execution:** Neither FastAPI nor any AI agent calls `subprocess.run()` directly on generated application code. All builds, linters, compilers, and test suites execute inside **ephemeral Docker containers** managed exclusively by the **Rust Sandbox Supervisor (`sdlc-sandboxd`)**.
2. **Rust Memory & Process Safety:** Using Rust (`tokio` async runtime + `bollard` Docker Engine API) for the sandbox supervisor and tool gateway prevents memory leaks, eliminates garbage-collection jitter during real-time log streaming, and keeps supervisor overhead under `30 MB` RSS.
3. **Fail-Closed Capability Model:** Every command, filesystem path, network flag, and resource limit defaults to denied unless explicitly permitted by the **Tool Gateway Allowlist**.

---

## 2. Threat Model & Mitigations

| Threat ID | Threat Vector | Impact if Unmitigated | Implemented Mitigation |
|---|---|---|---|
| **THR-01** | **Arbitrary Host Command Execution** | Generated code deletes host files, modifies platform DB, or installs host backdoors. | Ephemeral Docker container isolation; non-root UID (`10001`); host paths outside the target project workspace are never mounted. |
| **THR-02** | **Resource Exhaustion (DoS / OOM / Fork Bomb)** | Infinite loop or memory leak crashes developer workstation / platform API. | Strict Linux cgroup limits (`--memory`, `--memory-swap`, `--cpus`, `--pids-limit=128`) + Rust wall-clock timeout killer (`120s`). |
| **THR-03** | **Network Exfiltration / SSRF** | Malicious or hallucinated dependency phones out host tokens or probes local LAN/Postgres. | Untrusted build/test containers run with `--network=none` using pre-warmed offline Python/Rust dependency caches. |
| **THR-04** | **API Key / Secrets Leakage** | LLM API keys (`GEMINI_API_KEY`, `OPENAI_API_KEY`, JWT secret) leaked into generated code or logs. | Secret environment variables live strictly in `sdlc-backend` memory; never passed into `task-sandbox-*` containers; secret-pattern regex scanner checks commits before Gate 5/7. |
| **THR-05** | **Path Traversal via LLM Output** | Agent emits `file_path: "../../etc/passwd"` or symlink pointing outside workspace. | Rust Path Canonicalizer normalizes paths and rejects any target resolving outside `/var/sdlc/workspaces/{project_id}`. |
| **THR-06** | **Prompt Injection via Logs / Code Comments** | Malicious string in test stdout attempts to hijack downstream Quality or Architecture agents. | Logs truncated and wrapped in explicit data delimiters; Quality Agent output validated by strict Pydantic schemas and allowlisted tools. |
| **THR-07** | **Docker Socket Privilege Escalation** | Mounting `/var/run/docker.sock` inside the untrusted LLM agent process. | Only `sdlc-sandboxd` (the compiled, non-LLM Rust daemon) talks to the Docker Engine API; Python agents issue constrained JSON requests over an internal RPC endpoint. |

---

## 3. Rust Sandbox Supervisor & Tool Gateway (`sdlc-sandboxd`)

### 3.1 Component Architecture

```mermaid
flowchart TB
    PyOrch["Python Backend / Agents\n(Implementation, Quality, Release)"] -->|"HTTP/Unix Socket JSON\n(Bearer Internal Secret)"| Gate["Rust Tool Gateway\n(sdlc-sandboxd)"]

    subgraph RustCore["Rust Sandbox Supervisor (Memory-Safe Control)"]
        VAL["1. Request & Allowlist Validator\n(Command + Path Canonicalizer)"]
        LIM["2. Resource & Timeout Enforcer\n(Tokio Timer + Cgroup Caps)"]
        MGR["3. Docker Lifecycle Manager\n(Bollard Async Docker Client)"]
        STR["4. Bounded Log Streamer\n(2 MB Output Cap + Secret Scrubber)"]
    end

    Gate --> VAL --> LIM --> MGR
    MGR -->|"Ephemeral Container API"| Cont["Isolated Docker Container\n(non-root, network=none, cap-drop=ALL)"]
    Cont -->|"stdout / stderr"| STR -->|"Log Chunks + Exit Code"| PyOrch
```

### 3.2 Allowlisted Command Profiles (`Tool Gateway`)
LLM agents never pass arbitrary shell strings (`bash -c "..."`). Instead, they invoke symbolic **Action Profiles** mapped by `sdlc-sandboxd` to fixed `execve` argument vectors:

| Symbolic Action | Target Language | Exact Container Command Vector | Network Mode | Timeout |
|---|---|---|---|---|
| `python_lint` | Python | `["ruff", "check", "src", "tests"]` | `none` | `30s` |
| `python_typecheck` | Python | `["python", "-m", "py_compile", ...]` / `mypy` | `none` | `45s` |
| `python_test` | Python | `["pytest", "-v", "--tb=short", "--cov=src"]` | `none` | `120s` |
| `rust_check` | Rust | `["cargo", "check", "--offline", "--message-format=json"]` | `none` | `90s` |
| `rust_clippy` | Rust | `["cargo", "clippy", "--offline", "--", "-D", "warnings"]` | `none` | `90s` |
| `rust_test` | Rust | `["cargo", "test", "--offline"]` | `none` | `120s` |
| `rust_build_release` | Rust | `["cargo", "build", "--release", "--offline"]` | `none` | `180s` |
| `git_commit` *(host gateway)* | Workspace | Canonicalized `git add` + `git commit -m ...` (verified path) | N/A | `15s` |
| `release_docker_smoke` | Release | `docker build` + ephemeral health check (post-Gate 7 only) | `bridge` (local check) | `180s` |

---

## 4. Ephemeral Container Hardening Specification

Every sandbox container spawned by `sdlc-sandboxd` enforces the following mandatory Docker `HostConfig` security constraints:

| Parameter | Enforced Value | Security Purpose |
|---|---|---|
| `User` | `"10001:10001"` (non-root) | Prevents root privilege inside container namespace |
| `NetworkMode` | `"none"` (default) | Blocks outbound internet calls, data exfiltration, and access to `sdlc-postgres` |
| `CapDrop` | `["ALL"]` | Strips all Linux kernel capabilities (`CAP_NET_RAW`, `CAP_SYS_ADMIN`, etc.) |
| `SecurityOpt` | `["no-new-privileges:true"]` | Blocks `setuid`/`setgid` privilege escalation |
| `Memory` | `536870912` (`512 MB` Python) / `1073741824` (`1 GB` Rust `cargo`) | Prevents host OOM crashes on 8–16 GB RAM machines |
| `MemorySwap` | Equal to `Memory` (swap disabled) | Prevents disk-thrashing DoS |
| `NanoCpus` | `1_000_000_000` (`1.0 vCPU`) | Ensures dashboard & DB remain responsive during builds |
| `PidsLimit` | `128` (Python) / `256` (Rust `rustc` threads) | Stops fork bombs cleanly |
| `ReadonlyRootfs` | `true` (with bounded `tmpfs /tmp:size=128m,noexec`) | Prevents system binary tampering inside base image |
| `Binds` | `"{workspace_path}:/workspace:rw"` (or `:ro` during QA verification) | Mounts only the active project workspace; QA runs mount source `:ro` where possible |
| `AutoRemove` | `false` until logs collected $\rightarrow$ explicit `remove_container(force=true)` | Ensures zero orphaned stopped containers consume disk space |

---

## 5. Offline Pre-Warmed Sandbox Base Images (Python + Rust)

Because untrusted code execution containers run with `--network=none`, base sandbox images are built once during platform setup containing vetted offline dependency caches:

1. **`sdlc/sandbox-python:3.11`:**
   - Based on `python:3.11-slim-bookworm`.
   - Pre-installed wheelhouse: `fastapi`, `uvicorn`, `pydantic`, `httpx`, `pytest`, `pytest-cov`, `ruff`, `sqlalchemy`.
   - Runs as non-root `sandbox` user (`UID 10001`).
2. **`sdlc/sandbox-rust:1.80`:**
   - Based on `rust:1.80-slim-bookworm` with `clippy` and `rustfmt`.
   - Pre-populated `CARGO_HOME` vendor cache for curated safe crates (`serde`, `serde_json`, `tokio`, `axum`, `clap`, `thiserror`, `anyhow`, `reqwest`, `sqlx`-core/test utils) so `cargo check --offline` and `cargo test --offline` execute rapidly without network access.
3. **`sdlc/sandbox-polyglot:latest`:**
   - Combined **Python 3.11 + Rust 1.80** image for `python+rust` target projects (e.g., PyO3 native Rust extension modules callable from Python, or dual-service benchmarks).

---

## 6. Secret Hygiene & Static Security Checks

Before Gate 5 (`Build & Lint`) and Gate 7 (`Human Approval`) pass, the platform executes lightweight automated security checks:
1. **Regex Secret Scanner:** Scans generated files and Git diffs for common secret patterns (API prefixes `AIza...`, `sk-...`, private key headers `-----BEGIN ... PRIVATE KEY-----`, hardcoded JWT secrets). Any match fails the gate immediately.
2. **Static Security Linting:**
   - Python: `ruff` security rules (`S` / Bandit-equivalent checks such as `eval()`, `exec()`, `subprocess(..., shell=True)`, hardcoded passwords).
   - Rust: `cargo clippy` + forbidden `unsafe` block check unless explicitly justified in an `ADR-*`!
3. **Environment Variable Separation:**
   - Platform `.env` holds `DATABASE_URL`, `JWT_SECRET_KEY`, `GEMINI_API_KEY`, `OPENAI_API_KEY`, `INTERNAL_SANDBOX_TOKEN`.
   - Target project workspaces receive only sanitized `.env.example` templates.

---

## 7. Authentication, Authorization & Audit Controls

- **API Access Control:** Every REST route under `/api/v1/projects/*`, `/api/v1/runs/*`, and `/api/v1/artefacts/*` verifies `project.owner_id == current_user.id` (or `current_user.role == "ADMIN"`).
- **WebSocket Authorization:** Connections without a valid signed JWT or targeting an unauthorized `project_id` are immediately closed with WebSocket code `4001`/`4003`.
- **Immutable Audit Trail:** Every login attempt, gate approval/rejection, sandbox container ID, exit code, and commit hash is persisted to `audit_logs` with UTC timestamps for post-run forensic evaluation.

---

## 8. Document Navigation

- Proceed to [11_Testing_and_Evaluation.md](./11_Testing_and_Evaluation.md) for the multi-layer testing pyramid, security tests, and Final Year evaluation benchmarks.
- Proceed to [12_Development_Guidelines.md](./12_Development_Guidelines.md) for monorepo setup and coding conventions.
