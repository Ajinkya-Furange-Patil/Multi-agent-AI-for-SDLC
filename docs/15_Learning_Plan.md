# 15 — Team Learning and Upskilling Plan

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-15` |
| **Version** | `2.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `Report SPI-1.pdf` (Weeks 7, 8, 10), `12_Development_Guidelines.md`, `13_Implementation_Roadmap.md` |
| **Target Deadline** | **30 December 2026** (Accelerated 4-Week Delivery) |
| **Primary Owner** | All Team Members — Group No. 35 |

---

## 1. Executive Summary & Rapid Upskilling Strategy

With the project deadline locked at **30 December 2026**, there is no time for multi-week academic reading before writing code. Learning must be **action-oriented, parallelized, and directly coupled with Sprint 1 deliverables** (starting immediately on **Nov 29 – Dec 3, 2026**).

Each member learns **only what is strictly necessary** to build their architectural module, guided by concrete starter code templates, practical proof-of-concept (PoC) tasks, and curated references.

---

## 2. Immediate 4-Day Rapid Onboarding (Nov 29 – Dec 2, 2026)

Before Sprint 1 kicks off on Dec 1, all four members undergo an intensive 4-day shared ramp-up:

| Day | Date | Milestone Activity | Target Outcome |
|---|---|---|---|
| **Day 1** | Nov 29 | **Environment Setup & Tooling Check** | Install Python 3.10+, Node.js 20, Docker Desktop, and Rust (`rustup`). Verify `docker run hello-world` and `cargo --version`. |
| **Day 2** | Nov 30 | **Git Monorepo & Pydantic Crash Course** | Practice branch creation, Conventional Commits, and writing Pydantic v2 `BaseModel` classes with `@field_validator`. |
| **Day 3** | Dec 1 | **Architecture Alignment & Interface Freeze** | Read [04_System_Architecture.md](./04_System_Architecture.md), [07_Orchestration_Design.md](./07_Orchestration_Design.md), and [09_API_Specification.md](./09_API_Specification.md). Freeze JSON schemas. |
| **Day 4** | Dec 2 | **Starter PoC Completion** | Each member builds and demos their module's 50-line starter proof-of-concept (see Section 3). |

---

## 3. High-Velocity Learning Tracks by Team Member

### 3.1 Furange Ajinkya Nitesh (Roll No. 2413)
*Orchestration Layer, FastAPI Backend & Rust Sandbox Supervisor*

#### Key Learning Priorities (Dec 1 – Dec 10)
1. **FastAPI Async & JWT Authentication (Days 1–3):**
   - Writing async endpoints, dependency injection with `Depends()`, generating and validating JWT tokens with `PyJWT`, password hashing with `passlib`.
   - *Exercise:* Build a mini FastAPI app with `/login` returning a JWT and a protected `/projects` route verifying the token.
2. **Rust & Docker Control with `bollard` (Days 3–6):**
   - Rust error handling (`Result<T, E>`, `thiserror`), `tokio` async runtime basics (`#[tokio::main]`).
   - Using `bollard` to create ephemeral containers with `HostConfig` (memory cap `512MB`, `nano_cpus`, `network_mode: "none"`), attach to stdout/stderr, and enforce timeouts via `tokio::time::timeout`.
   - *Exercise:* Write a 80-line Rust CLI using `bollard` that executes `python -c "print('hello')"` in `python:3.11-slim` and kills it if it exceeds 5 seconds.
3. **LangGraph StateGraph & PostgreSQL Checkpointer (Days 7–10):**
   - Defining `StateGraph(SDLCState)`, adding nodes and conditional routers, persisting state with `AsyncPostgresSaver`, implementing `interrupt()` for human approval and resuming with `Command(resume=...)`.
   - *Exercise:* Build a 3-node cyclic graph that loops on simulated failure up to 3 times before terminating.

#### Curated Fast-Track Resources
- **FastAPI in 1 Hour:** `https://fastapi.tiangolo.com/tutorial/first-steps/`
- **LangGraph Quickstart:** `https://langchain-ai.github.io/langgraph/tutorials/introduction/`
- **Rust Bollard Examples:** `https://github.com/fussybeaver/bollard/tree/master/examples`

---

### 3.2 Pawar Avika Vinod (Roll No. 2450)
*Specialist Agents & Next.js Observability Dashboard UI*

#### Key Learning Priorities (Dec 1 – Dec 10)
1. **Next.js (App Router) + TypeScript & `shadcn/ui` (Days 1–4):**
   - App Router file structure (`app/layout.tsx`, `app/page.tsx`), Client Components (`"use client"`), Tailwind CSS layout utilities.
   - Installing `shadcn/ui` components: `Button`, `Dialog` (for approval modal), `Tabs` (artefact switching), `Badge` (stage status), `ScrollArea`.
   - *Exercise:* Create a responsive page with a 7-step pipeline visualizer and an approval modal dialog.
2. **Multi-Provider LLM & Structured Outputs (Days 4–7):**
   - Using **LiteLLM** or **LangChain** with Google Gemini and local Ollama (`qwen2.5-coder`).
   - Enforcing strict JSON/Pydantic structured output using `.with_structured_output()` to generate valid `BRDOutput` and `SRSOutput`.
   - *Exercise:* Write a Python script that prompts Gemini with a project vision and parses the output directly into `BRDOutput` without markdown fences.
3. **Real-Time WebSockets in React (Days 8–10):**
   - Using `useEffect` to manage a WebSocket connection (`ws://localhost:8000/ws/projects/{id}`), storing streamed log lines in React state, auto-scrolling terminal log viewer.
   - *Exercise:* Build a terminal log component that renders simulated incoming WebSocket log lines in real time.

#### Curated Fast-Track Resources
- **Next.js App Router Guide:** `https://nextjs.org/learn/dashboard-app`
- **shadcn/ui Setup:** `https://ui.shadcn.com/docs/installation/next`
- **LiteLLM Structured Outputs:** `https://docs.litellm.ai/docs/completion/json_mode`

---

### 3.3 Durge Samruddhi Rajesh (Roll No. 2467)
*Validation Gates, DAG Scheduling & Academic Documentation*

#### Key Learning Priorities (Dec 1 – Dec 10)
1. **Pydantic v2 Schema & Cross-Field Validation (Days 1–3):**
   - Deep Pydantic validation: `@model_validator(mode="after")` to verify that every `REQ-*` has at least one `AC-*` and references a valid `GOAL-*`.
   - Formatting readable validation failure reports so upstream agents know exactly what to fix during retry loops.
   - *Exercise:* Write a Pydantic model for `requirements.json` that rejects missing acceptance criteria or orphan IDs.
2. **Topological DAG Scheduling (`graphlib`) (Days 4–6):**
   - Using Python's standard library `graphlib.TopologicalSorter` to parse task dependencies, detect cyclic dependencies, and return parallelizable task execution batches.
   - *Exercise:* Write a function that takes a list of tasks with `depends_on` lists and prints the execution order or raises a `CycleError`.
3. **Static Linting & Regex Secret Scanning (Days 7–10):**
   - Parsing JSON output from `ruff check --output-format=json` and `cargo clippy --message-format=json`.
   - Building regex checks to scan Git diffs for API keys (`AIza...`, `sk-...`, `Bearer...`) before Gate 5 approval.
   - *Exercise:* Write a script that checks sample generated code strings and flags syntax or secret errors.

#### Curated Fast-Track Resources
- **Python `graphlib` Docs:** `https://docs.python.org/3/library/graphlib.html`
- **Pydantic v2 Validators:** `https://docs.pydantic.dev/latest/concepts/validators/`
- **Ruff Linter JSON Format:** `https://docs.astral.sh/ruff/`

---

### 3.4 Gupta Vaiza Babulal (Roll No. 2528)
*PostgreSQL Database, Git Artefact Repository & Evaluation Benchmarking*

#### Key Learning Priorities (Dec 1 – Dec 10)
1. **PostgreSQL & Async SQLAlchemy 2.x + Alembic (Days 1–4):**
   - Creating async SQLAlchemy models using `Mapped[]` and `mapped_column()`, configuring `asyncpg` with `async_sessionmaker`.
   - Initializing Alembic, configuring `env.py` for async models, generating and running migrations (`alembic upgrade head`).
   - *Exercise:* Spin up a PostgreSQL container, create `projects` and `artefacts` models, and run an automated migration.
2. **Programmatic Git & SHA-256 Hashing (Days 4–7):**
   - Using Python `subprocess` or `GitPython` to initialize workspaces, create branches (`run/1`), execute commits with structured commit messages, and read diffs.
   - Calculating file SHA-256 hashes using Python `hashlib`.
   - *Exercise:* Write a Python helper that initializes a Git repo, commits a markdown file, and returns its commit SHA and file hash.
3. **Traceability SQL Queries & Pytest Suites (Days 8–10):**
   - Writing SQL queries to traverse `traceability_links` and calculate **Traceability Coverage %** (`REQ` linked through to passing `Evidence`).
   - Writing `pytest` integration tests using `pytest-asyncio` and `httpx.AsyncClient` against the FastAPI endpoints.
   - *Exercise:* Write a pytest script that inserts a project, creates a run, inserts an artefact, and verifies the output via REST API.

#### Curated Fast-Track Resources
- **SQLAlchemy 2.0 Async Tutorial:** `https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html`
- **Alembic Async Migrations:** `https://alembic.sqlalchemy.org/en/latest/`
- **Pytest-Asyncio Docs:** `https://pytest-asyncio.readthedocs.io/`

---

## 4. Accelerated Two-Week Integration Sprint (Dec 1 – Dec 15)

| Day | Focus | Ajinkya (Backend/Rust) | Avika (UI/Agents) | Samruddhi (Gates/DAG) | Vaiza (DB/Git/Eval) |
|---|---|---|---|---|---|
| **Dec 1** | Monorepo Start | FastAPI scaffold & auth route | Next.js scaffold + Tailwind | Gate 1 & 2 Pydantic models | Docker PostgreSQL setup |
| **Dec 2** | Foundation | JWT token issue & verify | `shadcn/ui` components setup | Gate 3 SRS validator | SQLAlchemy async models |
| **Dec 3** | Subsystem | Rust hello-world CLI | LiteLLM Gemini API caller | DAG `TopologicalSorter` script | Alembic initial migration |
| **Dec 4** | Subsystem | Rust `bollard` container run | Agent 1 (BRD) prompt | Gate 4 Arch & DAG validator | Git repo manager class |
| **Dec 5** | Link 1 | Rust sandbox HTTP server | Agent 2 (SRS) prompt | Regex secret scanner | SHA-256 & artefact insert |
| **Dec 6** | Link 2 | FastAPI calls Rust sandbox | Agent 3 (Arch) prompt | Gate 5 build/lint check | Traceability table & queries |
| **Dec 7** | **Milestone M1** | **Pair Test:** FastAPI + Postgres + Rust Sandbox runs isolated test container. **Sprint 1 complete.** |
| **Dec 8** | LangGraph Start | LangGraph `StateGraph` setup | Pipeline Stepper UI component | Agent output test fixtures | DB checkpointer tables |
| **Dec 9** | Checkpointer | Postgres checkpointer hook | Artefact tree explorer UI | Gate 1–4 node integration | Artefact revision history |
| **Dec 10** | DAG Scheduler | Task scheduler node | Agent 4 (Impl) code prompt | Work item status transitions | Task execution records |
| **Dec 11** | Code Gen | Code build runner in Docker | Terminal log UI component | Linter output JSON parser | Commit SHA binding |
| **Dec 12** | QA & Rework | Gate 6 rework loop edge | Agent 5 (QA) test prompt | Defect report schema | Test case evidence DB insert |
| **Dec 13** | HITL Gate 7 | LangGraph `interrupt()` node | Approval modal dialog UI | Gate 7 decision evaluator | Human approval audit log |
| **Dec 14** | Release Agent | Agent 6 release packager | Release package UI card | Release checklist validator | Release manifest & tarball |
| **Dec 15** | **Milestone M2** | **Full Pipeline Run:** Vision -> BRD -> SRS -> Arch -> Code -> QA -> Gate 7 -> Release. **Sprint 2 complete.** |

---

## 5. Buddy Pair Cross-Training (Zero Blocker Policy)

To survive a 30-day delivery deadline, no team member works in complete isolation:

- **Buddy Pair 1 (Backend & Systems):** Furange Ajinkya $\leftrightarrow$ Gupta Vaiza
  - Vaiza knows how to run and debug the FastAPI server and Rust container runner.
  - Ajinkya knows how to run Alembic migrations and query the PostgreSQL database.
- **Buddy Pair 2 (Frontend, Agents & Rules):** Pawar Avika $\leftrightarrow$ Durge Samruddhi
  - Samruddhi knows how to edit agent prompts and run the Next.js frontend locally.
  - Avika knows how the Pydantic validation rules and DAG scheduler work.

---

## 6. Document Navigation

- Proceed to [13_Implementation_Roadmap.md](./13_Implementation_Roadmap.md) for the complete 4-week sprint milestones targeting **30 December 2026**.
- Return to [README.md](../README.md) for the master documentation directory.
