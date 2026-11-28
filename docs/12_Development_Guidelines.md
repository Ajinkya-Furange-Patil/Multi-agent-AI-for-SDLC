# 12 — Development Guidelines

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-12` |
| **Version** | `1.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `Report SPI-1.pdf` (Week 8 Collaboration Plan, §6.8) |
| **Primary Owner** | Furange Ajinkya Nitesh (Roll No. 2413) & Durge Samruddhi Rajesh (Roll No. 2467) |

---

## 1. Repository Structure (Planned Monorepo Layout)

All source code, Rust sandbox tooling, Next.js UI, Docker setups, and documentation live inside a single cleanly structured Git repository (`Multi-agent-AI-for-Software-Development-Team`):

```text
Multi-agent-AI-for-Software-Development-Team/
├── README.md                       # Root project overview & quickstart
├── docker-compose.yml              # Full local stack (Postgres, Rust runner, FastAPI, Next.js)
├── .env.example                    # Sanitized template (NEVER commit .env)
├── .gitignore
├── docs/                           # Complete technical documentation (01..14)
├── Semester 5 documents/           # Archived SPI-1 report, synopsis, sponsorship letter, diagrams
├── backend/                        # Python 3.10+ FastAPI + LangGraph + 6 Agents
│   ├── pyproject.toml              # Dependencies, ruff, mypy, pytest configuration
│   ├── alembic/                    # PostgreSQL schema migrations
│   ├── app/
│   │   ├── main.py                 # FastAPI entrypoint & lifespan hooks
│   │   ├── core/                   # Config, JWT auth, security, structured logging
│   │   ├── db/                     # SQLAlchemy models, async session, repositories
│   │   ├── api/v1/                 # REST route routers & WebSocket hub
│   │   ├── orchestration/          # LangGraph StateGraph, nodes, gates, scheduler
│   │   ├── agents/                 # 6 specialist agents + base contract + prompt templates
│   │   ├── llm/                    # LangChain / LiteLLM provider router & cost tracker
│   │   ├── sandbox_client/         # Typed HTTP/Unix-socket client for Rust sdlc-sandboxd
│   │   └── artefacts/              # Git repository manager & traceability engine
│   └── tests/                      # pytest unit & integration suites
├── sandbox-runner/                 # Rust Workspace (Sandbox Supervisor & Tool Gateway)
│   ├── Cargo.toml
│   ├── src/
│   │   ├── main.rs                 # Tokio HTTP/UDS server (sdlc-sandboxd)
│   │   ├── policy.rs               # Command allowlist & path canonicalization
│   │   ├── docker.rs               # Bollard Docker ephemeral container lifecycle
│   │   └── stream.rs               # Bounded stdout/stderr log streamer & secret scrubber
│   └── tests/                      # Rust unit & containment tests
├── frontend/                       # Next.js (React + TypeScript + Tailwind + shadcn/ui)
│   ├── package.json
│   ├── tsconfig.json
│   ├── vitest.config.ts            # Vite/Vitest unit testing configuration
│   ├── src/
│   │   ├── app/                    # Next.js App Router pages (Dashboard, Projects, Runs, Auth)
│   │   ├── components/             # shadcn/ui primitives & domain widgets (Pipeline, TraceGraph)
│   │   ├── lib/                    # Typed REST API client, WebSocket hook, auth helpers
│   │   └── types/                  # TypeScript interfaces mirroring Pydantic API contracts
│   └── tests/                      # Vitest component tests
├── docker/                         # Base Sandbox Dockerfiles
│   ├── sandbox-python.Dockerfile   # Python 3.11 + offline wheels (FastAPI, pytest, ruff)
│   ├── sandbox-rust.Dockerfile     # Rust 1.80 + offline cargo vendor cache + clippy
│   └── sandbox-polyglot.Dockerfile # Combined Python + Rust sandbox image
└── evals/                          # Controlled Evaluation Runner & Scenario Benchmarks
    ├── run_suite.py
    └── scenarios/
```

---

## 2. Language-Specific Coding Conventions

### 2.1 Python (`backend/`, `evals/`)
- **Version:** Python 3.10+ (targeting Python 3.11 in Docker).
- **Formatting & Linting:** `ruff format` and `ruff check` (configured in `pyproject.toml`, line length `100`).
- **Type Checking:** All public functions, FastAPI endpoints, LangGraph nodes, and SQLAlchemy models must include full PEP 484 type annotations and pass `mypy app/`.
- **Data Validation:** Use **Pydantic v2** (`BaseModel`, `Field`, `model_validator`) for all API payloads, agent structured outputs, and validation gates.
- **Async Discipline:** Never perform blocking file I/O (`open` on large bundles) or synchronous `requests`/`time.sleep` inside FastAPI async handlers or LangGraph async nodes; use `httpx.AsyncClient`, `asyncio`, or `anyio.to_thread`.
- **Docstrings:** Concise Google-style docstrings on every agent, gate, service function, and API route.

### 2.2 Rust (`sandbox-runner/`)
- **Toolchain:** Rust stable (`1.78+` / `1.80`).
- **Formatting & Linting:** All code must pass `cargo fmt --check` and `cargo clippy --all-targets -- -D warnings` with zero warnings.
- **Error Handling:** Use `thiserror` for structured domain errors (`PolicyError`, `ContainerTimeoutError`, `PathTraversalError`) and `anyhow` only at top-level startup. **Never** call `.unwrap()` or `.expect()` in request-handling paths.
- **Security Discipline:** Canonicalize paths via `std::fs::canonicalize` (or lexical normalization for uncreated targets) before verifying containment under the workspace root; pass commands strictly as `Vec<String>` argument vectors without invoking `sh -c`.

### 2.3 TypeScript & Next.js (`frontend/`)
- **Framework Stack:** Next.js (App Router, React 18/19), TypeScript (`strict: true`), Tailwind CSS, shadcn/ui, and Vitest (via Vite tooling) for fast unit testing.
- **Linting & Type Safety:** Must pass `npx tsc --noEmit`, `npm run lint` (ESLint), and `npx vitest run`.
- **API & WebSocket Safety:** Keep all API/WS payload types synchronized with [09_API_Specification.md](./09_API_Specification.md) in `src/types/`; wrap untrusted Markdown/log rendering with safe sanitizers so LLM outputs cannot inject XSS scripts.

---

## 3. Git Branching, Commits & Code Review Workflow

To prevent merge conflicts and maintain clear academic contribution logs across all four members of Group 35:

### 3.1 Branching Strategy
- `main`: Always buildable, tested, and demo-ready. Direct pushes to `main` are discouraged; merge via Pull Requests.
- **Feature Branches:** Named cleanly by subsystem and author:
  - `feat/ajinkya-langgraph-orchestrator`
  - `feat/avika-nextjs-traceability-ui`
  - `feat/samruddhi-architecture-gates`
  - `feat/vaiza-artefact-repo-qa`
  - `fix/<component>-<short-issue>`
  - `docs/<doc-update>`

### 3.2 Conventional Commit Standard
Follow `<type>(<scope>): <imperative summary>`:
- `feat(orch): add LangGraph Gate 4 DAG validation node`
- `feat(sandbox): implement Rust cgroup memory & timeout killer`
- `feat(ui): build WebSocket live sandbox log terminal`
- `fix(auth): enforce project ownership check on artefact download`
- `test(eval): add Customer Feedback benchmark scenario`
- `docs(api): document WebSocket replay since_seq parameter`

### 3.3 Pull Request Checklist
Before merging any PR into `main`:
1. Automated local/CI checks pass (`ruff`, `mypy`, `pytest`, `cargo clippy`, `cargo test`, `tsc --noEmit`, `vitest`).
2. At least **one peer teammate** reviews and approves the diff.
3. No `.env` files, API keys, or temporary `/var/sdlc` workspace artifacts are staged in Git.
4. Relevant `docs/*.md` contracts updated if an API route, DB column, or agent schema changed.

---

## 4. Local Development Environment Setup

### 4.1 Prerequisites
- Git 2.40+, Docker Desktop / Docker Engine 24+ (with Docker Compose v2)
- Python 3.10+ (`uv` or `venv` + `pip`)
- Rust toolchain (`rustup`, `cargo`, `rustc` 1.78+)
- Node.js 20 LTS + `npm` / `pnpm`
- At least one LLM API key (e.g. `GEMINI_API_KEY` or `OPENAI_API_KEY`) OR local **Ollama** installed

### 4.2 Quick Bootstrap Commands (Planned Target Setup)
```bash
# 1. Clone repository and create local environment file
git clone <repo-url>
cd Multi-agent-AI-for-Software-Development-Team
cp .env.example .env   # Fill POSTGRES_PASSWORD, JWT_SECRET_KEY, and LLM API keys

# 2. Build offline Python & Rust sandbox base images
docker build -f docker/sandbox-python.Dockerfile -t sdlc/sandbox-python:3.11 .
docker build -f docker/sandbox-rust.Dockerfile -t sdlc/sandbox-rust:1.80 .

# 3. Start PostgreSQL + Rust Sandbox Supervisor + Backend + Dashboard
docker compose up -d postgres
cd backend && alembic upgrade head && uvicorn app.main:app --reload --port 8000

# 4. Run Rust sandbox supervisor (in separate terminal or via docker compose)
cd sandbox-runner && cargo run --release

# 5. Run Next.js Observability Dashboard
cd frontend && npm install && npm run dev
```

---

## 5. Team Coordination & Documentation Hygiene

Aligned with `Report SPI-1.pdf` Week 10 (Communication & Reporting Plan):
- **Weekly Syncs:** Group 35 conducts weekly sprint reviews covering completed work items, blockers, integration contracts, and guide/mentor feedback.
- **Guide & Sponsor Reviews:** Milestone demonstrations and technical reviews are documented and cross-referenced against [13_Implementation_Roadmap.md](./13_Implementation_Roadmap.md).
- **Single Source of Truth:** Avoid duplicating schemas or secrets across code and docs; update Pydantic/SQLAlchemy models and keep `docs/08` and `docs/09` synchronized.

---

## 6. Document Navigation

- Proceed to [13_Implementation_Roadmap.md](./13_Implementation_Roadmap.md) for the Semester 6 phased timeline, milestones, and risk management.
- Proceed to [14_Decision_Records.md](./14_Decision_Records.md) for all Architecture Decision Records (`ADR-001`–`ADR-008`).
