# 04 — System Architecture

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-04` |
| **Version** | `1.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `Architecture.jpeg`, `Workflow.jpeg`, `Report SPI-1.pdf` (§5.2, §6) |
| **Primary Owner** | Durge Samruddhi Rajesh (Roll No. 2467) & Furange Ajinkya Nitesh (Roll No. 2413) |

---

## 1. Architectural Philosophy & Design Principles

The **Multi-Agent AI Software Development Life Cycle** platform is designed around an **artefact-driven, layered orchestration architecture** rather than a free-form conversational agent mesh. Five core architectural principles govern every layer:

1. **Artefact-Centric Communication:** Agents do not pass unstructured chat transcripts between stages. Every inter-stage hand-off occurs through typed, schema-validated, versioned artefacts stored in the **Shared Artefact Repository** and indexed in **PostgreSQL**.
2. **Separation of Control, Intelligence, and Execution:**
   - **Control Plane (LangGraph + FastAPI):** Deterministic state management, dependency graphs, validation gates, and human approval checkpoints.
   - **Intelligence Plane (LangChain / LiteLLM + 6 Agents):** Role-scoped LLM reasoning generating structured specifications, designs, code, and test suites.
   - **Execution Plane (Rust Sandbox Runner + Docker):** Memory-bounded, isolated container execution for untrusted builds, linters, compilers, and test suites.
3. **Hybrid Python + Rust Systems Architecture:** Python 3.10+ powers the AI orchestration ecosystem (LangGraph, FastAPI, LangChain/LiteLLM, SQLAlchemy), while **Rust** powers the deterministic **Sandbox Supervisor & Tool Gateway**—providing low-overhead memory/process management, strict resource enforcement, and safe filesystem/command mediation—alongside supporting both **Python** and **Rust** target workloads inside sandboxes.
4. **Fail-Closed Stage Governance:** No downstream stage executes on unvalidated upstream outputs. Every stage transition passes through an automated Validation Gate, with a mandatory Human Approval Gate prior to final Release.
5. **Full-Stack Observability:** Every workflow transition, LLM token call, sandbox stdout/stderr stream, and traceability edge is emitted to PostgreSQL and broadcast over WebSockets to the Next.js dashboard.

---

## 2. Six-Layer Technical Architecture

Matching `Workflow.jpeg` and `Architecture.jpeg`, the system is structured into six horizontal functional layers supported by a cross-cutting **Observability & Governance** spine and a **Configurable LLM Backend**:

```mermaid
flowchart TB
    subgraph L1["Layer 1: Presentation Layer (Next.js / React + TypeScript)"]
        UI1["Project Dashboard"]
        UI2["Workflow Monitor"]
        UI3["Artefact Explorer"]
        UI4["Approval Interface"]
        UI5["Execution Logs & Traceability"]
    end

    subgraph L2["Layer 2: API Service Layer (Python 3.10+ / FastAPI)"]
        API_AUTH["JWT Authentication"]
        API_PROJ["Project & Task APIs"]
        API_ART["Artefact Access APIs"]
        API_WS["WebSocket Stream Hub"]
        API_MON["Monitoring & Metrics APIs"]
    end

    subgraph L3["Layer 3: Orchestration & Governance Layer (LangGraph)"]
        ORCH_REG["Agent Registry"]
        ORCH_SM["Workflow State Manager"]
        ORCH_GATE["Validation & Approval Gates"]
        ORCH_REC["Recovery & Retry Handler"]
    end

    subgraph L4["Layer 4: Specialist AI Agents (Role-Based)"]
        AG1["1. Product & Business Analysis"]
        AG2["2. Requirements Engineering"]
        AG3["3. Solution Architecture"]
        AG4["4. Implementation & Integration"]
        AG5["5. Quality Engineering"]
        AG6["6. Release & DevOps"]
    end

    subgraph LLM["Configurable LLM Backend (LangChain / LiteLLM)"]
        LLM_GW["Unified ChatModel Router\n(Gemini | OpenAI | Claude | Ollama)"]
        LLM_COST["Prompt Templates & Token Tracker"]
    end

    subgraph L5["Layer 5: Execution Infrastructure (Rust + Docker)"]
        RUST_SUP["Rust Sandbox Supervisor\n(Process, Timeout & Cgroup Controller)"]
        RUST_GW["Tool Gateway\n(Git, Cargo, Ruff, Pytest Allowlist)"]
        DOCKER["Docker Isolated Containers\n(Python & Rust Ephemeral Sandboxes)"]
    end

    subgraph L6["Layer 6: Data & Shared Context Layer"]
        PG["PostgreSQL\n(State, Checkpoints, Tasks, Traceability, Audits)"]
        FS["Shared Artefact Repository\n(Local Filesystem + Git Workspaces)"]
        LOGS["Execution Logs & Evidence Store"]
    end

    L1 -->|"HTTPS REST + JWT + WebSockets"| L2
    L2 -->|"Task Triggers & State Queries"| L3
    L3 -->|"Typed Context Dispatch"| L4
    L4 <-->|"Structured Outputs & Prompts"| LLM
    L4 -->|"Build / Test / Git Commands"| L5
    L5 -->|"Isolated Runs"| DOCKER
    L3 <-->|"Checkpoints & Gate States"| L6
    L4 <-->|"Fetch / Store Artefacts"| L6
    L5 -->|"Commits, Reports & Logs"| L6
    L2 <-->|"Queries & Real-time Events"| L6
```

---

## 3. Detailed Component Breakdown

### 3.1 Layer 1: Presentation Layer (Observability Dashboard)
- **Technology:** **Next.js** (App Router, built on **React** + **TypeScript**), styled with **Tailwind CSS** and **shadcn/ui** components, using **Vite/Vitest** for fast component unit testing.
- **Note on Next.js & React Alignment:** The Semester 5 diagrams (`Architecture.jpeg`, `Workflow.jpeg`, `Report SPI-1.pdf` §6.7) specify a **React Observability Dashboard**. Next.js provides the production React framework (routing, layouts, TypeScript ergonomics), while Tailwind CSS and shadcn/ui deliver an accessible, dark/light-capable engineering console.
- **Core Modules:**
  - **Project Dashboard:** Create new projects from product vision statements, select target runtime (`python`, `rust`, `python+rust`), configure LLM profile, and monitor active runs.
  - **Workflow Monitor:** Interactive 7-phase state machine tracker highlighting current stage, gate pass/fail indicators, active agent, and retry counts.
  - **Artefact Explorer:** Tree navigator and rendered viewer (Markdown preview, Mermaid rendering, syntax-highlighted Python/Rust diffs, version selector).
  - **Traceability Matrix & Graph View:** Visualizes `REQ -> ADR -> TASK -> Commit -> TC -> Evidence` chains and highlights coverage gaps.
  - **Approval Interface:** Displays gate summaries and allows authorized users to submit `APPROVE` or `REJECT` (with rework feedback).
  - **Execution Logs Stream:** Real-time terminal viewer subscribing to `/ws/projects/{project_id}` for live container logs and LangGraph state events.

### 3.2 Layer 2: Python API Service Layer (FastAPI)
- **Technology:** Python 3.10+, **FastAPI**, **Uvicorn** (ASGI), **Pydantic v2**, **PyJWT** / **Passlib (bcrypt/argon2)**.
- **Responsibilities:**
  - **Authentication Middleware:** Issues and validates signed JWT access/refresh tokens (`FR-01`) and enforces user/project ownership checks.
  - **RESTful Resource Controllers:** Exposes `/api/v1/auth/*`, `/api/v1/projects/*`, `/api/v1/workflows/*`, `/api/v1/artefacts/*`, `/api/v1/traceability/*`, `/api/v1/gates/*`, and `/api/v1/metrics/*`.
  - **Async Background Task Dispatcher:** Launches and coordinates asynchronous LangGraph workflow runs without blocking HTTP request threads.
  - **WebSocket Event Broker:** Maintains per-project WebSocket subscriber channels pushing structured orchestration, agent, and sandbox stdout events in real time.

### 3.3 Layer 3: Orchestration & Governance Layer (LangGraph)
- **Technology:** **LangGraph** (`StateGraph` + `AsyncPostgresSaver` checkpointer).
- **Subcomponents (from `Workflow.jpeg`):**
  - **Agent Registry:** Maps logical lifecycle roles (`business_analyst`, `requirements_engineer`, `solution_architect`, `implementation_engineer`, `quality_engineer`, `release_devops`) to agent classes, prompt templates, Pydantic output models, and configured LLM profiles.
  - **Workflow State Manager:** Maintains canonical `WorkflowState` in PostgreSQL checkpoints, tracking active stage, work-item dependency DAG, artefact pointers, and retry counters.
  - **Validation & Approval Gates:** Executes deterministic structural/semantic validators between stages and triggers LangGraph `interrupt()` at `Gate 6 / Human Approval`.
  - **Recovery & Exception Handling:** Catches transient LLM timeouts (exponential backoff + fallback model), sandbox timeouts, and schema validation failures, routing diagnostic payloads back to the responsible stage up to `max_retries`.

### 3.4 Layer 4: Specialist AI Agents & Configurable LLM Backend
- **Six Specialist Agents:** Strictly scoped role executors defined in detail in [06_Agent_Specifications.md](./06_Agent_Specifications.md). Each agent receives an immutable `AgentContext` bundle (only the upstream artefacts and contracts required for its role) and produces typed structured outputs + files.
- **Configurable LLM Backend (`LangChain` + `LiteLLM`):**
  - Unified interface routing requests to **Google Gemini**, **OpenAI**, **Anthropic Claude**, or **Local Ollama** endpoints.
  - **Per-Agent Model Binding:** Supports cost/capability optimization—for example, reasoning-heavy models for Solution Architecture and Implementation, lighter/faster models for Business Analysis or formatting, or full local Ollama execution for offline/cost-free testing.
  - **Telemetry Interceptor:** Records `provider`, `model_name`, `prompt_tokens`, `completion_tokens`, `latency_ms`, and `estimated_cost_usd` for every LLM invocation into PostgreSQL.

### 3.5 Layer 5: Execution Infrastructure (Rust + Python + Docker)
A defining architectural strength of the Semester 6 implementation is the **Rust + Python + Docker** execution architecture:

```mermaid
flowchart LR
    Agent["Implementation / Quality Agent\n(Python Control Plane)"] -->|"gRPC / Local HTTP JSON\nExecution Request"| RustSup["Rust Sandbox Supervisor & Tool Gateway\n(sdcl-sandboxd binary)"]
    RustSup -->|"1. Validate Command Allowlist &\nPath Boundaries"| Policy["Security Policy Enforcer"]
    RustSup -->|"2. Spawn Bounded Container\n(bollard / Docker API)"| Container["Ephemeral Docker Container\n(Non-root, --network=none, Cgroups)"]
    Container -->|"Python (pytest, ruff) |\nRust (cargo build, test, clippy)"| Results["Bounded Stdout/Stderr &\nExit Code + Artefacts"]
    Results -->|"3. Stream & Destroy Container"| RustSup
    RustSup -->|"Structured ExecutionResult JSON +\nReal-time Log Chunks"| Agent
```

Why **Rust** is used alongside **Python** and **Docker**:
1. **Rust Sandbox Supervisor (`sdlc-runner` / `sdlc-sandboxd`):** Written in Rust using `tokio` and Docker Engine API (`bollard`) / subprocess controls. Because the supervisor manages container creation, PTY/log streaming, wall-clock timeouts, memory/CPU cgroup monitoring, and path-traversal checks, Rust delivers **memory safety without garbage-collection pauses** and an ultra-low memory footprint (`< 30 MB` RSS)—critical on 8–16 GB RAM academic workstations.
2. **Tool Gateway Enforcement:** All repository tools (`git`, `pytest`, `ruff`, `cargo build`, `cargo test`, `cargo clippy`, `docker build` in release checks) execute through an explicit Rust command allowlist rather than raw `sh -c` LLM shell execution.
3. **Polyglot Target Runtime Support:** Ephemeral Docker images support both **Python 3.11-slim** (`FastAPI`, `pytest`, `ruff`) and **Rust 1.80-slim** (`cargo`, `clippy`, `rustc`) target projects generated by the Implementation Agent.

### 3.6 Layer 6: Data & Shared Context Layer
- **PostgreSQL (Metadata, State & Traceability):** Managed via SQLAlchemy 2.x (Async) + Alembic migrations. Stores users, projects, workflow runs, LangGraph checkpoints, work items (`TASK-*`), requirements (`REQ-*`), ADRs (`ADR-*`), test cases (`TC-*`), validation gates, `traceability_links`, LLM usage telemetry, and immutable `audit_logs`.
- **Shared Artefact Repository (Local Filesystem + Git):**
  - Each project receives an isolated workspace directory (`/var/sdlc-workspaces/{project_id}/`) initialized as a Git repository.
  - Structured documents (`docs/brd.md`, `docs/srs.md`, `docs/architecture.md`, `contracts/openapi.yaml`), generated source (`src/`), tests (`tests/`), and release bundles (`release/`) are committed on dedicated branches/commits with SHA-256 checksums recorded in PostgreSQL.

---

## 4. Runtime & Deployment Topology (Docker Compose)

For local development and controlled Final Year evaluation, the entire platform launches cleanly via `docker-compose.yml`:

| Service Container | Technology | Exposed Port | Memory Budget (16 GB Host) | Role |
|---|---|---|---|---|
| `sdlc-postgres` | PostgreSQL 16-alpine | `5432` (internal/dev) | `512 MB` | Primary relational DB & LangGraph checkpoints |
| `sdlc-sandboxd` | Rust (`sdlc-runner`) | `8090` (internal HTTP/Unix socket) | `64 MB` | Rust sandbox supervisor & tool gateway |
| `sdlc-backend` | Python 3.11 + FastAPI + LangGraph | `8000` | `1.5 GB` | REST/WebSocket API + Orchestrator + 6 Agents |
| `sdlc-dashboard` | Next.js (Node 20) | `3000` | `512 MB` | React/TypeScript Observability Dashboard |
| `sdlc-ollama` *(optional)* | Ollama | `11434` | `4–8 GB` (if local LLM) | Local LLM inference fallback |
| `task-sandbox-*` *(ephemeral)* | Python/Rust Slim Image | *None (isolated)* | `512 MB–1 GB` per run | Short-lived build & test execution containers |

---

## 5. Cross-Cutting Observability & Governance Spine

Mapped directly from the right-hand vertical pillar in `Workflow.jpeg`:
- **Real-time Dashboard:** WebSocket broadcasts keep UI views synchronized without polling overhead.
- **Workflow Tracking:** Every stage entry/exit updates `project_runs.current_stage` and timestamps duration for KPI measurement.
- **Audit Logs:** Immutable append-only table capturing actor (`user_id` or `agent_name`), action, target entity, correlation ID, and timestamp.
- **Security & Access Control:** JWT validation on API/WS boundaries + strict Rust Tool Gateway containment at the execution boundary.

---

## 6. Document Navigation

- Continue to [05_System_Workflow.md](./05_System_Workflow.md) for the 7-phase pipeline, state machine, swimlanes, and sequence diagrams.
- Continue to [06_Agent_Specifications.md](./06_Agent_Specifications.md) for the complete contract of each of the six agents.
