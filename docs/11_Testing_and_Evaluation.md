# 11 — Testing and Evaluation Strategy

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-11` |
| **Version** | `1.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `Report SPI-1.pdf` (§1, §4.6, §6.9, §9.9), Synopsis (§3, §12, §14) |
| **Primary Owner** | Gupta Vaiza Babulal (Roll No. 2528) & Pawar Avika Vinod (Roll No. 2450) |

---

## 1. Dual Verification Scope

Testing in this project spans two distinct dimensions:
1. **Platform Software Testing:** Verifying that the FastAPI backend, LangGraph orchestrator, Rust `sdlc-sandboxd` supervisor, PostgreSQL/Git repository, and Next.js dashboard function reliably, deterministically, and securely.
2. **Controlled Prototype Evaluation (Empirical Research):** Benchmarking the complete multi-agent platform across controlled software delivery scenarios to measure **Lifecycle Completion**, **Traceability Coverage**, **Task-Completion Rate**, **Artefact Consistency**, and **Coordination Effort** against a disconnected manual AI baseline.

---

## 2. Multi-Layer Platform Testing Pyramid

| Layer | Target Stack | Tooling | Execution Frequency | Coverage & Pass Criteria |
|---|---|---|---|---|
| **Unit Tests** | Python (Schemas, Gates, DAG Scheduler, Mocked Agents) | `pytest`, `pytest-asyncio`, `pytest-cov` | Every commit / PR | `>= 80%` branch/line coverage on core orchestration & gate modules |
| **Unit Tests** | Rust (`sdlc-sandboxd` Path Canonicalizer, Allowlist, Policy) | `cargo test`, `cargo clippy` | Every commit / PR | 100% pass on allowlist, path-traversal, and timeout logic |
| **Unit Tests** | Frontend (Dashboard views, State badges, Traceability components) | `Vitest` (Vite test runner) + React Testing Library | Every commit / PR | All UI rendering and WebSocket reducer unit tests pass |
| **Integration Tests** | FastAPI + PostgreSQL + LangGraph Checkpointer + Git | `pytest` + Docker Compose test DB | Every feature merge | Checkpoint pause/resume, HITL `Command(resume=...)`, DB migrations, JWT auth |
| **Sandbox Security Tests** | Rust `sdlc-sandboxd` + Live Docker Engine | `pytest` + `cargo test --ignored` (Docker-enabled) | Weekly / Pre-milestone | Verifies network isolation, cgroup OOM handling, timeout kill, non-root execution |
| **End-to-End (E2E) Benchmarks** | Full Stack + Live LLM (or deterministic replay cassettes) | Evaluation Runner CLI (`evals/run_suite.py`) | Phase 5 Benchmark | Controlled Scenarios A–D achieve target KPIs |

---

## 3. Core Platform Test Suites

### 3.1 Orchestration & Validation Gate Tests (`backend/tests/`)
- **Gate Schema Rejection Tests:** Feed malformed JSON, missing `REQ-*` references, or cyclic `depends_on` graphs into Gates 2, 3, and 4; verify exact rejection diagnostics and `retry_count` increment.
- **DAG Scheduling & Deadlock Tests:** Verify `TASK-02` (depending on `TASK-01`) stays `BLOCKED` until `TASK-01` transitions to `IMPLEMENTED`, and verify topological execution order.
- **Rework Routing & Circuit Breaker Tests:** Simulate Gate 6 returning `CODE_DEFECT` vs `DESIGN_CONTRACT_DEFECT`; assert routing to Implementation vs Architecture, and assert transition to `HUMAN_ESCALATION` at `retry_count > 3`.
- **Checkpointer & HITL Resume Tests:** Interrupt workflow at Gate 7, recreate LangGraph graph instance simulating server restart, send `Command(resume={"action": "APPROVE"})`, and verify clean continuation to Release.

### 3.2 Rust Sandbox & Security Containment Tests (`sandbox-runner/tests/`)
- **Path Traversal Prevention:** Submit `../../etc/passwd`, `/root/.ssh/id_rsa`, and symlink-escape payloads; verify immediate `403/PolicyViolation` rejection prior to container spawn.
- **Command Allowlist Enforcement:** Attempt arbitrary shell injection (`pytest && curl evil.com`, `bash -c id`); verify rejection because commands run without shell interpolation (`execve` fixed vectors).
- **Timeout & Fork-Bomb Containment:** Run an intentional infinite loop (`while True: pass`) and process-spawn stress test inside `sdlc/sandbox-python` and `sdlc/sandbox-rust`; verify `sdlc-sandboxd` kills container at timeout (`exit_code` timeout status) and destroys container cleanly with zero orphaned Docker containers.
- **Network Isolation Check:** Attempt an outbound HTTP/DNS request inside the sandbox; verify failure under `--network=none`.
- **Secret Scanner Verification:** Inject a mock `AIzaSy...` or `sk-...` key into a generated Python/Rust file; verify Gate 5 blocks commit and flags secret violation.

---

## 4. Controlled Evaluation Benchmark Scenarios

Consistent with the Project Synopsis (§14) and `Report SPI-1.pdf` (Page 12 & §6.9), the prototype is evaluated on **four controlled project scenarios** covering Python, Rust, and rework loops:

| Scenario ID | Scenario Name | Target Stack | Functional Scope & Source | Key Validation Focus |
|---|---|---|---|---|
| **EVAL-A** | **Customer Feedback Capability** *(Synopsis §14 Case Study)* | Python (`FastAPI` + SQLite/in-memory) | Feedback submission (`POST`), validation (rating 1–5), persistence, retrieval (`GET`), summary stats. | End-to-end 7-phase completion from short product vision; BRD $\rightarrow$ SRS $\rightarrow$ OpenAPI $\rightarrow$ Code $\rightarrow$ QA `pytest` $\rightarrow$ Release. |
| **EVAL-B** | **Auth & Product Catalog CRUD API** *(`Report SPI-1.pdf` p. 12)* | Python (`FastAPI` + JWT) | `REQ-001` User Login & JWT validation (`TASK-05`), `REQ-002` Product Catalog Add/Update CRUD (`TASK-10`, `TASK-11`). | Multi-task DAG dependency scheduling (`TASK-05` auth middleware before catalog routes) & full 1:N linked-chain traceability (`TC-12`, `TC-20`, `TC-21`). |
| **EVAL-C** | **Memory-Safe Log / Telemetry Analyzer** *(Rust + Python Benchmark)* | Rust (`cargo` CLI/service) + Python wrapper | High-throughput structured log parser in Rust (`serde_json`) tested via `cargo test` & `clippy`, plus Python integration script. | Demonstrates Rust + Python polyglot sandbox isolation, memory footprint bounding, and offline Cargo compilation (`--offline`). |
| **EVAL-D** | **Controlled Defect & Rework Recovery** *(Fault Injection)* | Python (`FastAPI`) | Deliberately inject a flawed OpenAPI field or failing assertion during Phase 5/6. | Verifies Gate 6 `FAIL` $\rightarrow$ structured `FailureFeedback` $\rightarrow$ Implementation `v2` fix $\rightarrow$ Gate 6 `PASS` without manual context re-entry. |

---

## 5. Quantitative Evaluation KPIs & Formulas

Directly matching `Report SPI-1.pdf` Sections 1, 4.6, 6.9, and 9.9, every evaluation run automatically computes five empirical indicators saved in `project_runs.metrics_summary`:

### 5.1 Lifecycle Completion Rate (`LCR`)
Measures whether a product vision progresses through all 7 phases and reaches `COMPLETED` (with Gate 7 Human Approval and Release packaging) within bounded retries:

$$\text{LCR (\%)} = \frac{\text{Runs Reaching } \texttt{COMPLETED}}{\text{Total Evaluated Runs}} \times 100$$

*(Target Prototype Benchmark: $\ge 85\%$ across controlled scenarios.)*

### 5.2 Requirements-to-Verification Traceability Coverage (`TCov`)
Measures completeness of the linked chain `REQ -> ADR -> TASK -> Commit -> TC -> VerificationEvidence(PASS)`:

$$\text{TCov (\%)} = \frac{|\{\text{REQ}_i \in \text{SRS} \mid \exists \text{ complete passing chain from } \text{REQ}_i \text{ to } \text{Evidence}_{\text{PASS}}\}|}{|\text{SRS.functional\_requirements}|} \times 100$$

*(Target Prototype Benchmark: $100\%$ enforced by Gate 6 prior to Human Approval.)*

### 5.3 Task-Completion Rate (`TCR`)
Measures how reliably individual `TASK-*` work items pass Gate 5 build/lint and Gate 6 verification:
- **First-Pass TCR:** Percentage of `TASK-*` passing Gate 5 & 6 with `retry_count == 0`.
- **Bounded-Retry TCR:** Percentage of `TASK-*` passing within `retry_count <= 3`.

$$\text{TCR}_{\text{bounded}} (\%) = \frac{\text{Verified } \texttt{TASK-*} \text{ within } \le 3 \text{ retries}}{\text{Total } \texttt{TASK-*} \text{ in Architecture}} \times 100$$

### 5.4 Coordination Effort Reduction (`CER`)
Quantifies the core thesis of the project—reducing manual human context transfers compared to using disconnected single-assistant chat workflows.

We count **Manual Coordination Events (`MCE`)**:
- In **Baseline (Manual Disconnected AI Chat):** Each manual copy-paste of BRD/SRS/Architecture/error logs between separate AI chat sessions, manual task tracking, and manual test command invocation counts as an `MCE`.
- In **Proposed Platform:** Only initial Vision submission + Gate 7 Human Approval (plus any escalated retry interventions) require human action (`MCE_platform`).

$$\text{CER (\%)} = \frac{\text{MCE}_{\text{baseline}} - \text{MCE}_{\text{platform}}}{\text{MCE}_{\text{baseline}}} \times 100$$

### 5.5 Resource, Latency & Cost Efficiency
Recorded per run from `llm_invocations` and `sandbox_executions`:
- Total Wall-Clock Run Duration (`seconds`, excluding human wait time at Gate 7)
- Total LLM Token Consumption (`prompt_tokens + completion_tokens`) and Estimated USD Cost (`$0.00` under Ollama local profile)
- Peak Sandbox Container Memory (`MB` RSS) & Rust `sdlc-sandboxd` RSS (`MB`)

---

## 6. Comparative Evaluation Protocol (Baseline vs. Platform)

During Sprint 4 (Dec 23 – Dec 28, 2026), Group 35 conducts a controlled comparison on **EVAL-A** and **EVAL-B**:
1. **Run 1 (Disconnected AI Baseline):** One team member executes the scenario using standalone chat prompts (manually transferring vision $\rightarrow$ requirements $\rightarrow$ architecture $\rightarrow$ code $\rightarrow$ tests $\rightarrow$ manual Docker test execution), logging time, manual copy-paste count (`MCE`), and traceability gaps.
2. **Run 2 (Multi-Agent SDLC Platform):** Submit the identical product vision to the platform across 3 repeated runs (testing both Cloud LLM and Ollama fallback) and record all automated KPIs from `GET /api/v1/runs/{run_id}/metrics`.
3. **Result Compilation:** Tabulate comparative findings (tables + charts) for the Final Year Project Report ("Black Book") and Capstone Viva.

---

## 7. Document Navigation

- Proceed to [12_Development_Guidelines.md](./12_Development_Guidelines.md) for repository layout, coding conventions, and Git workflow.
- Proceed to [13_Implementation_Roadmap.md](./13_Implementation_Roadmap.md) for the Semester 6 sprint schedule and team task allocation.
