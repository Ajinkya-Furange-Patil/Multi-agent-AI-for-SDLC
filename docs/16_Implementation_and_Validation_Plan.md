# 16 — Implementation and Validation Plan

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-16` |
| **Version** | `1.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `docs/01`–`docs/15`, `README.md`, `Report SPI-1.pdf` |
| **Hard Delivery Deadline** | **30 December 2026** |
| **Primary Owner** | All Team Members — Group No. 35 |

---

## Plan Overview

This document translates all 15 engineering specifications (`DOC-01` through `DOC-15`) into a concrete, phase-by-phase implementation and validation plan. It defines **what to build**, **in what order**, **who owns each module**, and **how to verify** every deliverable across Sprints 1–4 through final submission on **30 December 2026**.

```mermaid
flowchart LR
    P0["Phase 0\nMonorepo &\nEnv Setup"]
    P1["Phase 1\nCore Infra:\nDB + Auth +\nRust Sandbox"]
    P2["Phase 2\nOrchestration:\nLangGraph +\nLLM + Agents 1–3"]
    P3["Phase 3\nExecution:\nAgents 4–6 +\nNext.js UI"]
    P4["Phase 4\nE2E Integration\n& Benchmarks"]
    P5["Phase 5\nFreeze, Docs\n& Viva Prep"]

    P0 --> P1 --> P2 --> P3 --> P4 --> P5
```

---

## Phase 0 — Monorepo Setup & Development Environment

> **Sprint Alignment:** Dec 1 (Day 0, pre-sprint)  
> **Owners:** All 4 team members (Ajinkya leads, Samruddhi documents)

### 0.1 What to Build

| Task | Detail |
|---|---|
| **Monorepo scaffold** | Create directory tree: `backend/`, `sandbox-runner/`, `frontend/`, `docker/`, `evals/`, `docs/` per [12_Development_Guidelines.md](./12_Development_Guidelines.md) (§1) |
| **`.env.example`** | Template with `POSTGRES_PASSWORD`, `JWT_SECRET_KEY`, `GEMINI_API_KEY`, `OPENAI_API_KEY`, `INTERNAL_SANDBOX_TOKEN` — **never** commit real `.env` |
| **`.gitignore`** | Covers `.env`, `*.pyc`, `/target`, `node_modules/`, `/var/sdlc/` workspace dirs |
| **Git branching** | Set `main` as protected; each member creates their feature branch per [12_Development_Guidelines.md](./12_Development_Guidelines.md) (§3.1) |
| **`docker-compose.yml` skeleton** | Define all 5 services: `sdlc-postgres`, `sdlc-sandboxd`, `sdlc-backend`, `sdlc-dashboard`, optional `sdlc-ollama` |

### 0.2 Validation Checklist

- [ ] `git clone` → directory structure matches [12_Development_Guidelines.md](./12_Development_Guidelines.md) §1
- [ ] `.env.example` present; `.env` **not** tracked by Git (`.gitignore` verified)
- [ ] `docker-compose.yml` parses cleanly (`docker compose config`)
- [ ] All 4 members can clone, branch, and open a PR to `main`
- [ ] Conventional commit format enforced (at least 1 verified commit per member)

---

## Phase 1 — Core Infrastructure: PostgreSQL, JWT Auth & Rust Sandbox

> **Sprint Alignment:** Sprint 1 — Dec 1–7, 2026 | **Exit Milestone M1: Dec 7**  
> **Owners:** Ajinkya (FastAPI + Rust Runner), Samruddhi (Gate models), Vaiza (DB schema)

### 1.1 PostgreSQL Database & Alembic Migrations

**What to build (from [08_Data_and_Artifact_Design.md](./08_Data_and_Artifact_Design.md)):**

| Component | File Path | Key Details |
|---|---|---|
| SQLAlchemy async models | `backend/app/db/models.py` | 14 tables: `users`, `projects`, `project_runs`, `artefacts`, `requirements`, `architecture_decisions`, `work_items`, `test_cases`, `traceability_links`, `validation_gates`, `human_approvals`, `sandbox_executions`, `llm_invocations`, `audit_logs` |
| Alembic initial migration | `backend/alembic/versions/001_initial_schema.py` | All FK constraints, ENUM types, composite indexes per [08_Data_and_Artifact_Design.md](./08_Data_and_Artifact_Design.md) §3 |
| Async session factory | `backend/app/db/session.py` | `async_sessionmaker` with `AsyncPostgresSaver` pool |
| Repository pattern | `backend/app/db/repositories/` | CRUD classes for each domain entity |

**Key schema invariants:**
- `artefacts`: `UNIQUE(run_id, artefact_type, name, version)` + partial index `WHERE is_latest = TRUE`
- `audit_logs`: Application-level `UPDATE`/`DELETE` prohibited (append-only)
- `traceability_links`: Composite indexes on `(run_id, source_type, source_code)` and `(run_id, target_type, target_code)`

### 1.2 FastAPI Auth & Project CRUD

**What to build (from [09_API_Specification.md](./09_API_Specification.md) §2–3):**

| Endpoint | Method | Notes |
|---|---|---|
| `/api/v1/auth/register` | `POST` | `argon2id` / `bcrypt` password hash |
| `/api/v1/auth/login` | `POST` | Returns `access_token` (30m) + `refresh_token` (7d) |
| `/api/v1/auth/refresh` | `POST` | Refresh token rotation |
| `/api/v1/auth/me` | `GET` | Bearer JWT required |
| `/api/v1/projects` | `POST` / `GET` | Create from vision; list with status filter |
| `/api/v1/projects/{id}` | `GET` / `DELETE` | Fetch metadata; soft-delete |

**Code structure:**
```text
backend/app/
  core/config.py           # Pydantic Settings (loads .env)
  core/security.py         # JWT sign/verify (PyJWT), password hash
  api/v1/auth.py           # Auth router
  api/v1/projects.py       # Project CRUD router
  db/repositories/users.py
  db/repositories/projects.py
```

### 1.3 Rust Sandbox Supervisor (`sdlc-sandboxd`)

**What to build (from [10_Execution_and_Security.md](./10_Execution_and_Security.md) §3–5):**

| Rust Module | File | Responsibility |
|---|---|---|
| `main.rs` | `sandbox-runner/src/main.rs` | Tokio HTTP/UDS server entry point |
| `policy.rs` | `sandbox-runner/src/policy.rs` | Command allowlist + path canonicalization (rejects `../`, absolute paths) |
| `docker.rs` | `sandbox-runner/src/docker.rs` | Bollard async Docker client: create, start, wait, remove ephemeral containers |
| `stream.rs` | `sandbox-runner/src/stream.rs` | Bounded stdout/stderr streamer (2 MB cap), secret scrubber (`AIza...`, `sk-...` regex) |

**Container hardening defaults (every sandbox):**
```text
User: 10001:10001 | NetworkMode: none | CapDrop: ALL | SecurityOpt: no-new-privileges:true
Memory: 512MB (Python) / 1GB (Rust) | NanoCpus: 1.0
PidsLimit: 128/256 | ReadonlyRootfs: true | AutoRemove: false (until logs collected)
```

**Offline sandbox images to build (once):**
- `sdlc/sandbox-python:3.11` — from `python:3.11-slim-bookworm` + `fastapi`, `pytest`, `pytest-cov`, `ruff`
- `sdlc/sandbox-rust:1.80` — from `rust:1.80-slim-bookworm` + vendor cache (`serde`, `tokio`, `axum`, `clap`)
- `sdlc/sandbox-polyglot:latest` — combined Python + Rust image

### 1.4 Validation Gates for Phase 1

#### Database Validation
- [ ] `alembic upgrade head` completes without errors on clean PostgreSQL 16 container
- [ ] All 14 tables created with correct columns, FK constraints, and indexes (verify via `psql \d+`)
- [ ] `audit_logs` insert succeeds; UPDATE/DELETE attempted and rejected at application layer

#### Auth Validation
- [ ] `POST /auth/register` → user stored with hashed password (`argon2id`/`bcrypt`, **never** plaintext)
- [ ] `POST /auth/login` → valid credentials return JWT; invalid credentials return `401`
- [ ] Protected endpoint (`GET /auth/me`) rejects expired/missing token with `401`
- [ ] Refresh token rotation works; old refresh token invalidated after use

#### Rust Sandbox Validation
- [ ] `cargo clippy --all-targets -- -D warnings` → zero warnings
- [ ] `cargo test` (unit) → 100% pass on:
  - Path traversal: `../../etc/passwd`, `/root/.ssh/id_rsa` → immediate `PolicyViolation`
  - Command allowlist: `pytest && curl evil.com` → rejected (no shell interpolation)
  - Timeout: infinite loop `while True: pass` inside `sdlc/sandbox-python` → killed at 120s, zero orphaned containers
  - Network isolation: outbound HTTP inside sandbox → fails (`network=none`)
- [ ] `sdlc-sandboxd` RSS < 30 MB when idle (verify via `docker stats`)
- [ ] `pytest` runs `exit_code == 0` inside Python sandbox container → result returned to caller
- [ ] `cargo test --offline` runs inside Rust sandbox container → result returned to caller

---

## Phase 2 — Orchestration Engine, LLM Backend & Agents 1–3

> **Sprint Alignment:** Sprint 2 — Dec 8–15, 2026 | **Exit Milestone M2: Dec 15**  
> **Owners:** Ajinkya (LangGraph StateGraph, checkpointing), Avika (Agents 1–3 prompts), Samruddhi (Gates 1–4), Vaiza (Git artefact manager)

### 2.1 LangGraph `StateGraph` & Checkpointing

**What to build (from [07_Orchestration_Design.md](./07_Orchestration_Design.md) §2–5):**

```text
backend/app/orchestration/
  graph.py          # Compile StateGraph with AsyncPostgresSaver
  state.py          # SDLCState TypedDict (ArtefactPointer, TaskStateItem, FailureFeedback)
  nodes/
    initiate.py     # Phase 1: Create ProjectBrief + Git workspace
    business_analyst.py
    requirements_engineer.py
    solution_architect.py
    implementation.py   # (Phase 3)
    quality.py          # (Phase 3)
    hitl.py             # human_approval_gate with LangGraph interrupt()
    release.py          # (Phase 3)
    escalation.py       # human_escalation node
  gates/
    gate_1.py  gate_2.py  gate_3.py  gate_4.py
    gate_5.py  gate_6.py  gate_7.py  # (Phase 3)
  scheduler.py      # schedule_next_task (topological DAG selector)
```

**`SDLCState` must track (from [07_Orchestration_Design.md](./07_Orchestration_Design.md) §3):**
- `project_id`, `run_id`, `thread_id` (LangGraph checkpoint key)
- `current_stage` (`StageName` Literal union)
- `artefact_refs: dict[str, ArtefactPointer]` — lightweight pointers ONLY, never raw file contents
- `work_items: dict[str, TaskStateItem]` with `status`, `retry_count`, `depends_on`
- `retry_counts: dict[str, int]` and `max_retries: int` (default 3)
- `pending_feedback: FailureFeedback | None`
- `events: Annotated[list[dict], add]` — append-only timeline

**Checkpoint setup:**
```python
config = {"configurable": {"thread_id": f"{project_id}:{run_id}"}}
# AsyncPostgresSaver backed by same PostgreSQL instance (separate schema/prefix)
```

### 2.2 LangChain / LiteLLM Provider Router

**What to build (from [04_System_Architecture.md](./04_System_Architecture.md) §3.4, [03_SRS.md](./03_SRS.md) FR-04):**

```text
backend/app/llm/
  router.py          # Unified ChatModel: Gemini | OpenAI | Claude | Ollama
  cost_tracker.py    # Records provider, model, prompt_tokens, completion_tokens, latency_ms, cost_usd to llm_invocations
  fallback.py        # Exponential backoff (2s, 4s, 8s) + provider cascade
```

**Provider support:** Google Gemini, OpenAI, Anthropic Claude, local Ollama  
**Per-agent model override:** `llm_config.agent_overrides.solution_architect = {provider, model}`

### 2.3 Git Artefact Repository Manager

**What to build (from [08_Data_and_Artifact_Design.md](./08_Data_and_Artifact_Design.md) §4):**

```text
backend/app/artefacts/
  git_manager.py     # init_workspace(project_id), commit_artefact(path, msg), get_commit_sha()
  versioning.py      # Store to artefacts table: version+1 on rework, is_latest flag swap
  traceability.py    # Insert traceability_links edges (GOAL->REQ->ADR->TASK->COMMIT->TC->EVIDENCE)
  checksum.py        # sha256_checksum of every file before store
```

**Workspace root:** `/var/sdlc/workspaces/{project_id}/`  
**Git commit format:** `docs(brd): generate business requirements v1 [run-1]`  
**Branch strategy:** Each run on `run/{run_number}` branch off `main`

### 2.4 Agent 1 — Product & Business Analysis Agent

**What to build (from [06_Agent_Specifications.md](./06_Agent_Specifications.md) §2):**

```python
# backend/app/agents/business_analyst.py
class BusinessAnalystAgent(BaseAgent):
    system_prompt = "You are a Principal Product & Business Analyst..."
    llm_temperature = 0.3
    output_model = BRDOutput  # Pydantic v2
```

**`BRDOutput` schema (Pydantic v2 required):**
```python
class BRDOutput(BaseModel):
    problem_statement: str
    stakeholders: list[Stakeholder]       # {role, needs, priority}
    business_goals: list[BusinessGoal]   # {goal_id: "GOAL-01", description, priority}
    scope_in: list[str]
    scope_out: list[str]
    assumptions: list[str]
    constraints: list[str]
    success_metrics: list[SuccessMetric] # {metric_id, name, target_value}
```

**Artefact output:** `docs/brd.md` + `docs/brd.json` committed to Git workspace

### 2.5 Validation Gate 2 (BRD Schema & Goal Clarity)

**Gate 2 checks (from [07_Orchestration_Design.md](./07_Orchestration_Design.md) §4.3):**
1. Valid `BRDOutput` Pydantic JSON schema (zero `ValidationError`)
2. `len(business_goals) >= 1` and `len(stakeholders) >= 1`
3. `len(scope_in) >= 1` and `len(scope_out) >= 1`
4. `len(success_metrics) >= 1`
5. Zero placeholder tokens: `TODO`, `TBD`, `...` (regex scan on all string fields)

**On FAIL:** Append Pydantic error list to agent context → retry (`retry_count + 1`)  
**On retry exhaustion (>3):** Transition to `HUMAN_ESCALATION`

### 2.6 Agent 2 — Requirements Engineering Agent

**What to build (from [06_Agent_Specifications.md](./06_Agent_Specifications.md) §3):**

**`SRSOutput` schema includes:**
- `functional_requirements: list[FR]` — `{req_id: "REQ-001", parent_goal_id: "GOAL-01", title, description, priority: MUST|SHOULD|COULD}`
- `non_functional_requirements: list[NFR]` — `{nfr_id, category, description, measurable_target}`
- `user_stories: list[UserStory]`
- `use_cases: list[UseCase]`
- `acceptance_criteria: list[AC]` — `{ac_id: "AC-001", req_id, given, when, then, verification_method}`

**Artefact output:** `docs/srs.md` + `docs/requirements.json`

### 2.7 Validation Gate 3 (SRS Completeness & Testability)

**Gate 3 checks:**
1. Every `REQ-*` has `parent_goal_id` referencing an existing `GOAL-*` from pinned BRD
2. Every `REQ-*` has **at least 1** `AC-*` in Given/When/Then format
3. All `req_id` values are unique and non-empty
4. `NFR-*` IDs unique; each has `measurable_target`
5. Zero placeholder tokens

**On FAIL:** Send orphan/missing AC report to Requirements Engineer agent + retry

### 2.8 Agent 3 — Solution Architecture Agent

**What to build (from [06_Agent_Specifications.md](./06_Agent_Specifications.md) §4):**

**`ArchitectureOutput` schema includes:**
- `system_boundaries & components`: Module tree with `{name, file_path, responsibility, language}`
- `technology_selection`: Exact dependency list (compatible with sandbox images)
- `data_design`: Entities, SQL schemas, relationships
- `interface_contracts`: API routes or Rust/Python module signatures; generates `contracts/openapi.yaml`
- `architecture_decisions`: `{adr_id: "ADR-01", req_ids: [...], title, decision, rationale, alternatives_considered}`
- `work_items`: `{task_id: "TASK-01", target_language, req_ids, adr_ids, target_files, depends_on, acceptance_criteria_ids}`

**Artefact output:** `docs/architecture.md` + `docs/architecture.json` + `contracts/openapi.yaml` + `docs/adrs/ADR-*.md`

### 2.9 Validation Gate 4 (Architecture & `REQ->ADR->TASK` Coverage)

**Gate 4 checks:**
1. Every `REQ-*` from SRS covered by ≥ 1 `ADR-*` **and** ≥ 1 `TASK-*` (100% forward coverage)
2. `work_items.depends_on` graph is a **strict DAG** (topological sort passes — no cycles)
3. All `target_files` are relative paths strictly inside workspace (no `..` or absolute paths)
4. Mermaid diagrams pass syntax check (parse without error)
5. `contracts/openapi.yaml` or `interface_spec.json` parse without error

### 2.10 Validation Gates for Phase 2

#### LangGraph Orchestrator
- [ ] `WorkflowState` persists to PostgreSQL checkpoint table on every node transition
- [ ] After simulated server restart, graph resumes from last checkpoint with correct `current_stage`
- [ ] `SDLCState` never contains raw file contents — only `ArtefactPointer` metadata
- [ ] Topological DAG selector correctly blocks `TASK-02` until `TASK-01 == IMPLEMENTED`
- [ ] Deadlock guard fires if all tasks `BLOCKED` with zero runnable → `HUMAN_ESCALATION`

#### LLM Router
- [ ] Gemini API call succeeds with valid API key; fallback to Ollama when Gemini returns `429`
- [ ] `llm_invocations` row inserted with `provider`, `model`, `prompt_tokens`, `completion_tokens`, `cost_usd` per call
- [ ] Per-agent model override respected (`solution_architect` uses configured override)

#### Git Artefact Manager
- [ ] `git init` creates workspace at `/var/sdlc/workspaces/{project_id}/`
- [ ] Rework scenario: re-running Agent 1 creates `brd.json v2`, not overwriting `v1`; `is_latest` flag swaps
- [ ] `sha256_checksum` in `artefacts` table matches `sha256sum` of actual file on disk
- [ ] `traceability_links` row inserted for `GOAL-01 -> REQ-001` after Gate 3 pass

#### Agent 1 — BRD
- [ ] Given valid project vision → BRD contains ≥ 1 `GOAL-*`, stakeholder, `scope_in`, `scope_out`, metric
- [ ] Gate 2 rejects BRD with `TODO` placeholder → retry increments `retry_count`
- [ ] Gate 2 rejects BRD with zero `business_goals` → error message routed back to agent

#### Agent 2 — SRS
- [ ] Every `REQ-*` in `requirements.json` references a valid `GOAL-*` from pinned BRD
- [ ] Every `REQ-*` has ≥ 1 `AC-*` in Given/When/Then format
- [ ] Gate 3 rejects SRS with orphan `REQ-*` (no parent `GOAL-*`) → error routed back
- [ ] All `req_id` values unique, immutable on minor revision

#### Agent 3 — Architecture
- [ ] All `REQ-*` from SRS appear in ≥ 1 `ADR-*` and ≥ 1 `TASK-*` (Gate 4 coverage check passes)
- [ ] `work_items.depends_on` graph with circular dependency → Gate 4 topological sort detects cycle → reject
- [ ] `contracts/openapi.yaml` valid YAML and parses via OpenAPI validator
- [ ] `docs/adrs/ADR-01.md` committed to Git workspace with correct format

---

## Phase 3 — Code Generation, QA, Human Approval & Next.js Dashboard

> **Sprint Alignment:** Sprint 3 — Dec 16–22, 2026 | **Exit Milestone M3: Dec 22**  
> **Owners:** Ajinkya (WebSocket, Gate 7 HITL), Avika (Agents 4–6, frontend), Samruddhi (Gates 5 & 6, secret scanner), Vaiza (traceability SQL, pytest integration)

### 3.1 Agent 4 — Implementation & Integration Agent

**What to build (from [06_Agent_Specifications.md](./06_Agent_Specifications.md) §5):**

```python
# backend/app/agents/implementation.py
class ImplementationAgent(BaseAgent):
    llm_temperature = 0.1
    output_model = ImplementationOutput
```

**Agent workflow:**
1. Receive assigned `WorkItem` (`TASK-xx`) + `ArchitectureOutput` + `SRSOutput` acceptance criteria
2. Generate Python and/or Rust source code targeting `target_files` in workspace
3. Send sandbox request to `sdlc-sandboxd` → build + lint inside ephemeral Docker container
4. Git commit with format: `feat(TASK-05): implement login API [REQ-001] [ADR-01]`
5. Return `ImplementationOutput` with `git_commit_sha`, `build_status`, `unit_test_status`

**Traceable commit format:**  
`feat(TASK-{id}): {title} [{REQ-ids}] [{ADR-ids}]`

### 3.2 Validation Gate 5 (Build, Lint & Unit Sanity)

**Gate 5 checks (from [07_Orchestration_Design.md](./07_Orchestration_Design.md) §4.3):**
1. Non-empty Git diff (commit SHA recorded and differs from previous `HEAD`)
2. Static check succeeds inside sandbox: `ruff check src tests` / `cargo check --offline` → `exit_code == 0`
3. Linter passes: `cargo clippy -- -D warnings` / `python -m py_compile` → `exit_code == 0`
4. All `modified_files` match or extend `target_files` from `ArchitectureOutput` (no architecture drift)
5. **Secret scanner:** regex scan on Git diff for `AIza...`, `sk-...`, `-----BEGIN * PRIVATE KEY-----` → any match = immediate FAIL

**On FAIL:** Capture exact compiler/linter stderr from `sdlc-sandboxd`, route as `FailureFeedback` back to Implementation Agent

### 3.3 Agent 5 — Quality Engineering Agent

**What to build (from [06_Agent_Specifications.md](./06_Agent_Specifications.md) §6):**

```python
# backend/app/agents/quality.py
class QualityEngineeringAgent(BaseAgent):
    llm_temperature = 0.1
    output_model = QualityReportOutput
```

**Agent workflow:**
1. Receive `SRSOutput` (`REQ-*`, `AC-*`) + `ArchitectureOutput` contracts + `ImplementationOutput` commit SHA
2. Generate `TC-*` test scenarios mapped to each `AC-*`
3. Write test scripts to `tests/qa/test_*.py` (Python) and/or `tests/*.rs` (Rust)
4. Execute full test suite in fresh Docker sandbox → emit `VerificationEvidence`
5. If FAIL, classify each defect: `CODE_DEFECT` or `DESIGN_CONTRACT_DEFECT`

**`QualityReportOutput` schema:**
```python
test_cases: list[TC]        # {tc_id, req_id, ac_id, task_id, title, test_type, status: PASS|FAIL}
overall_status: Literal["PASS", "FAIL"]
coverage_summary: CoverageSummary
defects: list[Defect]       # {defect_id, tc_id, severity, root_cause_stage, summary, stderr_excerpt}
```

### 3.4 Validation Gate 6 (Test Coverage & Verification)

**Gate 6 checks (from [07_Orchestration_Design.md](./07_Orchestration_Design.md) §4.3):**
1. Every `REQ-*` and `AC-*` has ≥ 1 executed `TC-*` (100% test-to-requirement mapping)
2. All `TC-*` show `status == "PASS"` (zero skipped or mocked core assertions)
3. No `CRITICAL` or `HIGH` severity static security/lint violations
4. `defects` list is empty

**On FAIL — Routing Logic:**
- `CODE_DEFECT` → route to `schedule_next_task` (Implementation fix loop)
- `DESIGN_CONTRACT_DEFECT` → route to `run_solution_architect` (Architecture rework)
- `retry_count > max_retries(3)` → `HUMAN_ESCALATION`

### 3.5 Human Approval Gate (Gate 7 HITL)

**What to build (from [07_Orchestration_Design.md](./07_Orchestration_Design.md) §5.2):**

```python
# LangGraph node
def human_approval_gate(state: SDLCState) -> dict:
    interrupt({
        "summary": build_approval_summary(state),  # REQ coverage, TC count, commit SHA, artefact links
        "gate_report_ref": state["artefact_refs"]["VERIFICATION_EVIDENCE"]
    })
```

**FastAPI side:** `POST /api/v1/runs/{run_id}/approve`  
```python
await graph.ainvoke(
    Command(resume={"action": decision.action, "comments": decision.comments, "reviewer_id": user.id}),
    config={"configurable": {"thread_id": thread_id}}
)
```

**On APPROVE:** → `run_release_devops`  
**On REJECT → Implementation:** → `schedule_next_task` with reviewer comments as `FailureFeedback`  
**On REJECT → Requirements:** → `run_requirements_engineer`

### 3.6 Agent 6 — Release & DevOps Agent

**What to build (from [06_Agent_Specifications.md](./06_Agent_Specifications.md) §7):**

**Hard runtime guard (before execution):**
```python
assert gate_6_status == "PASSED" and gate_7_status == "APPROVED"  # else GovernanceViolationError
```

**`ReleaseOutput` artefacts:**
```text
release/Dockerfile
release/docker-compose.yml
release/.env.example
release/deploy.sh
release/RELEASE_NOTES.md
release/release_manifest.json         # {release_version, source_commit_sha, verification_evidence_id}
release/release_package_v1.0.0.tar.gz
```

**Final action:** `run/{run_number}` branch fast-forwards/merges to `main`, annotated tag `v1.0.0-run{N}`

### 3.7 FastAPI WebSocket Event Broker

**What to build (from [09_API_Specification.md](./09_API_Specification.md) §6):**

```text
backend/app/api/v1/websocket.py
  WS endpoint: ws://localhost:8000/ws/projects/{project_id}?token=<jwt>&since_seq=0
```

**Event types to emit:**

| Event Type | Trigger |
|---|---|
| `RUN_STATUS_CHANGED` | Run starts/pauses/resumes/completes/aborts |
| `STAGE_STARTED` | Orchestrator enters agent node |
| `AGENT_COMPLETED` | Agent finishes structured output |
| `ARTEFACT_CREATED` | New versioned artefact stored |
| `GATE_EVALUATED` | Validation gate returns PASS/FAIL |
| `TASK_STATUS_CHANGED` | Work item state changes |
| `SANDBOX_LOG_LINE` | Real-time build/test log chunk |
| `APPROVAL_REQUIRED` | LangGraph pauses at Gate 7 |
| `WORKFLOW_ERROR` | Circuit breaker trip |

**Keepalive:** `PING` every 25s; **Replay:** `since_seq` parameter for reconnecting clients

### 3.8 Next.js Observability Dashboard

**What to build (from [04_System_Architecture.md](./04_System_Architecture.md) §3.1, [03_SRS.md](./03_SRS.md) §5.1):**

```text
frontend/src/
  app/
    page.tsx                  # Login redirect
    dashboard/page.tsx        # Project list + "New Project" button
    projects/[id]/page.tsx    # Project detail + run monitor
    runs/[runId]/
      page.tsx                # Pipeline Stepper (7 phases)
      artefacts/page.tsx      # Artefact Explorer + Diff Viewer
      traceability/page.tsx   # Linked-chain graph (REQ->ADR->TASK->Commit->TC->Evidence)
      approval/page.tsx       # Human Approval Modal
      logs/page.tsx           # Live WebSocket terminal
  components/
    PipelineStepper.tsx       # 7-phase status badges (active/blocked/failed)
    ArtefactViewer.tsx        # Markdown preview + syntax-highlighted code
    TraceabilityGraph.tsx     # Interactive linked-chain node graph
    ApprovalModal.tsx         # Approve / Request Rework form
    LogTerminal.tsx           # WebSocket log viewer
  lib/
    api.ts                    # Typed REST client (matches 09_API_Specification.md)
    websocket.ts              # WS hook (auto-reconnect, since_seq replay)
    auth.ts                   # JWT storage + refresh
  types/
    api.ts                    # TypeScript interfaces mirroring Pydantic schemas
```

**TypeScript strict:** `tsc --noEmit` must pass with zero errors  
**XSS safety:** LLM-generated Markdown rendered with sanitizer (DOMPurify or equivalent)

### 3.9 Validation Gates for Phase 3

#### Agent 4 — Implementation
- [ ] Given `TASK-05` (login API), agent produces `src/api/auth.py` with correct JWT implementation
- [ ] Git commit SHA recorded in `work_items.commit_sha` and `artefacts` table
- [ ] Gate 5: `ruff check` passes on generated Python code → `exit_code == 0`
- [ ] Gate 5: Secret scanner blocks commit containing mock `AIzaSy...` key
- [ ] Architecture drift: file outside `target_files` list → Gate 5 fails

#### Agent 5 — Quality Engineering
- [ ] Every `AC-*` from SRS has ≥ 1 `TC-*` mapped (100% AC coverage enforced)
- [ ] All `TC-*` status = `PASS` → Gate 6 passes; any `FAIL` → Gate 6 fails with `defects`
- [ ] `CODE_DEFECT` → Implementation retry; `DESIGN_CONTRACT_DEFECT` → Architecture retry
- [ ] 4th retry (exceeds `max_retries=3`) → workflow goes to `HUMAN_ESCALATION`
- [ ] `verification_evidence.json` committed to Git with `overall_status: PASS`

#### Gate 7 — Human Approval
- [ ] Gate 6 PASS → dashboard shows `AWAITING_HUMAN_APPROVAL` status
- [ ] `POST /runs/{run_id}/approve` with `APPROVE` → LangGraph resumes → Release executes
- [ ] `POST /runs/{run_id}/approve` with `REJECT` + `target_rework_stage=IMPLEMENTATION` → workflow re-enters Implementation
- [ ] Attempting approve before Gate 6 PASS → `400 GATE_VALIDATION_REJECTED`

#### Agent 6 — Release
- [ ] `GovernanceViolationError` raised if Gate 6 or Gate 7 not PASSED/APPROVED in DB
- [ ] `release/Dockerfile` and `release/docker-compose.yml` generated and committed
- [ ] `release_package_v1.0.0.tar.gz` created with correct `sha256_checksum` in `release_manifest.json`
- [ ] Git tag `v1.0.0-run1` created after release completes

#### WebSocket
- [ ] Dashboard receives `SANDBOX_LOG_LINE` events within < 500ms of container stdout
- [ ] Client reconnects with `since_seq` → receives missed events (replay buffer works)
- [ ] WS connection with invalid JWT → closed with code `4001`

#### Next.js Dashboard
- [ ] `npx tsc --noEmit` → zero TypeScript errors
- [ ] `npx vitest run` → all component tests pass
- [ ] Pipeline Stepper shows correct phase as active/completed/blocked in real time
- [ ] Artefact Viewer renders BRD/SRS/Architecture markdown correctly
- [ ] Traceability graph renders `REQ-001 -> ADR-01 -> TASK-05 -> commit -> TC-12 -> PASS` chain
- [ ] Approval Modal submits APPROVE/REJECT with comments; confirmation returned from API

---

## Phase 4 — Full E2E Integration, Benchmarking & Sponsor Review

> **Sprint Alignment:** Sprint 4 — Dec 23–28, 2026 | **Exit Milestone M4: Dec 28**  
> **Owners:** All 4 members | Vaiza leads benchmark execution

### 4.1 Traceability Matrix & Coverage Engine

**What to build (from [09_API_Specification.md](./09_API_Specification.md) §5, [08_Data_and_Artifact_Design.md](./08_Data_and_Artifact_Design.md) §3.3):**

```text
GET /api/v1/runs/{run_id}/traceability
  Returns: { nodes: [...], edges: [...] }  # Complete REQ->ADR->TASK->COMMIT->TC->EVIDENCE graph

GET /api/v1/runs/{run_id}/traceability/coverage
  Returns: { total_requirements, mapped_to_architecture, verified_by_passing_tests,
             traceability_coverage_pct, orphan_requirements: [] }
```

**Coverage formula:**

$$\text{TCov (\%)} = \frac{|\text{REQ}_i \text{ with complete passing chain to Evidence}|}{|\text{SRS.functional\_requirements}|} \times 100$$

### 4.2 Evaluation Scenario Execution

**Four controlled scenarios (from [11_Testing_and_Evaluation.md](./11_Testing_and_Evaluation.md) §4):**

| Scenario | Stack | Vision | Key Check |
|---|---|---|---|
| **EVAL-A** | Python (FastAPI + SQLite) | "Build a REST service for feedback submission (rating 1–5) and admin retrieval" | Full 7-phase E2E: BRD→SRS→OpenAPI→Code→pytest→Release |
| **EVAL-B** | Python (FastAPI + JWT) | Auth + Product Catalog CRUD with `REQ-001` (Login) and `REQ-002` (CRUD) | Multi-task DAG (`TASK-05` auth before catalog routes), 1:N traceability |
| **EVAL-C** | Rust + Python | High-throughput log parser in Rust + Python wrapper | Rust sandbox offline `cargo test`, polyglot isolation |
| **EVAL-D** | Python (FastAPI) | Intentionally flawed OpenAPI spec | Gate 6 FAIL → FailureFeedback → v2 fix → Gate 6 PASS (no manual re-entry) |

**Evaluation runner:**
```text
evals/
  run_suite.py              # CLI: python run_suite.py --scenario EVAL-A --runs 3
  scenarios/
    eval_a.json             # Vision statement + expected REQ count
    eval_b.json
    eval_c.json
    eval_d.json             # Includes fault injection spec
```

### 4.3 KPI Measurement & Comparison

**KPIs to record per run (from [11_Testing_and_Evaluation.md](./11_Testing_and_Evaluation.md) §5):**

| KPI | Formula | Target |
|---|---|---|
| **LCR** (Lifecycle Completion Rate) | `Runs COMPLETED / Total Runs × 100` | ≥ 85% |
| **TCov** (Traceability Coverage) | REQs with passing Evidence chain / Total REQs × 100 | 100% |
| **TCR** (Task-Completion Rate) | TASK-* verified within ≤ 3 retries / Total TASK-* × 100 | ≥ 85% |
| **CER** (Coordination Effort Reduction) | `(MCE_baseline - MCE_platform) / MCE_baseline × 100` | Log manually |
| **Wall-clock duration** | Seconds (excluding human wait at Gate 7) | Record |
| **LLM token cost** | Sum from `llm_invocations.cost_usd` | Record |
| **Sandbox peak RSS** | `docker stats` during run | < 1 GB |

**Baseline comparison (EVAL-A and EVAL-B):**
1. Manual disconnected AI baseline run: log every copy-paste context transfer (`MCE_baseline`)
2. Platform run × 3 (Gemini, Claude, Ollama): capture `GET /api/v1/runs/{id}/metrics`
3. Tabulate results for Black Book

### 4.4 Full Test Suite Execution

```bash
# Python
cd backend && pytest tests/ -v --cov=app --cov-report=term-missing

# Rust
cd sandbox-runner && cargo test && cargo test --ignored  # Docker-enabled security tests

# Frontend
cd frontend && npx vitest run

# Integration
docker compose -f docker-compose.test.yml up --abort-on-container-exit
```

### 4.5 Validation Gates for Phase 4

#### Full E2E Benchmarks
- [ ] **EVAL-A**: Reaches `COMPLETED` with `TCov = 100%` on ≥ 2 of 3 runs
- [ ] **EVAL-B**: Multi-task DAG executes `TASK-05` before `TASK-10`/`TASK-11`; full traceability chain recorded
- [ ] **EVAL-C**: Rust `cargo test --offline` runs in sandbox; polyglot image used; `sdlc-sandboxd` RSS < 30 MB
- [ ] **EVAL-D**: Gate 6 FAIL detected; `FailureFeedback` routed; v2 artefacts created; Gate 6 PASS on retry ≤ 3
- [ ] `GET /traceability/coverage` returns `traceability_coverage_pct: 100.0` after each completed run
- [ ] `GET /metrics` returns all KPI fields populated correctly

#### Test Suite Coverage
- [ ] Python `pytest`: ≥ 80% branch/line coverage on `app/orchestration/` and `app/agents/`
- [ ] Rust `cargo test`: 100% pass on allowlist, path traversal, timeout, OOM, network isolation
- [ ] Vitest: all UI component tests pass, zero failures

#### KPIs
- [ ] LCR ≥ 85% across EVAL-A through EVAL-D
- [ ] TCov = 100% enforced by Gate 6 (platform never releases with orphan requirements)
- [ ] TCR ≥ 85% within 3 retries
- [ ] Peak sandbox RSS ≤ 1 GB (Python 512 MB, Rust 1 GB)
- [ ] `sdlc-sandboxd` RSS < 30 MB throughout runs

#### Sponsor Review
- [ ] Live demonstration of EVAL-A complete run to Vishal Shah (Talakunchi Networks)
- [ ] Dashboard, traceability graph, and audit log shown live
- [ ] Formal sponsor sign-off documented for Black Book

---

## Phase 5 — Code Freeze, Black Book & Capstone Viva

> **Sprint Alignment:** Final Sprint — Dec 29–30, 2026 | **Hard Deadline: Dec 30**  
> **Owners:** Samruddhi (documentation), Ajinkya (deployment package), all members (viva)

### 5.1 Code Freeze & Release

- [ ] All feature branches merged to `main` via reviewed PRs
- [ ] `main` passes full CI: `ruff`, `mypy`, `pytest`, `cargo clippy`, `cargo test`, `tsc --noEmit`, `vitest`
- [ ] `docker compose up` starts all services with **zero manual configuration** (beyond `.env` setup)
- [ ] Git release tag `v1.0.0-final` created on `main`
- [ ] No `.env` files, test workspace artifacts, or hardcoded API keys in repo

### 5.2 Black Book (MSBTE Final Year Project Report)

**Required sections from project documents:**

| Black Book Section | Source Documents |
|---|---|
| Abstract & Problem Statement | [01_Project_Overview.md](./01_Project_Overview.md), [02_Problem_Statement_and_Scope.md](./02_Problem_Statement_and_Scope.md) |
| Literature Review & Gap Analysis | [01_Project_Overview.md](./01_Project_Overview.md) (§4.1), [02_Problem_Statement_and_Scope.md](./02_Problem_Statement_and_Scope.md) (§2) |
| System Architecture Diagrams | [04_System_Architecture.md](./04_System_Architecture.md) (Mermaid exports) |
| 7-Phase Workflow & State Machine | [05_System_Workflow.md](./05_System_Workflow.md) (Mermaid exports) |
| Agent Specifications | [06_Agent_Specifications.md](./06_Agent_Specifications.md) |
| Database ERD & Schema | [08_Data_and_Artifact_Design.md](./08_Data_and_Artifact_Design.md) (§2–3) |
| API Specification | [09_API_Specification.md](./09_API_Specification.md) |
| Security Architecture | [10_Execution_and_Security.md](./10_Execution_and_Security.md) |
| Testing Strategy | [11_Testing_and_Evaluation.md](./11_Testing_and_Evaluation.md) |
| Benchmark Results (Tables + Charts) | EVAL-A through EVAL-D KPI data |
| ADRs | [14_Decision_Records.md](./14_Decision_Records.md) |
| Sponsorship Letter | [Sponfership-Letter.jpeg](../Semester%205%20documents/Sponfership-Letter.jpeg) |
| Team Contribution Log | Daily commit history from Git log |

### 5.3 Viva Demonstration Script

**Suggested live demo sequence (10–15 min):**
1. Open `http://localhost:3000` → Login
2. Create project: "Customer Feedback Service" (EVAL-A vision, Python stack, Gemini model)
3. Click "Start Run" → watch Pipeline Stepper advance Phase 1 → Phase 2 (BRD) in real time
4. Show Artefact Explorer: open `docs/brd.md` → `docs/srs.md` (requirements with `REQ-001..REQ-004`)
5. Watch Phase 4 (Architecture): open `contracts/openapi.yaml`, show `TASK-*` dependency graph
6. Watch Phase 5 (Implementation): live sandbox log terminal showing `ruff`, `pytest`
7. Show Gate 6 pass: `TCov = 100%` on traceability graph
8. Click "Approve" in Human Approval Modal → Phase 7 (Release) executes
9. Download `release_package_v1.0.0.tar.gz`
10. Open `GET /api/v1/runs/{id}/metrics` → show LCR, TCov, TCR values

### 5.4 Final Checklist

- [ ] `docker compose up` → all core services healthy within 60 seconds on demo machine
- [ ] EVAL-A full run completes successfully in demo environment
- [ ] Black Book printed and bound with sponsorship letter
- [ ] Viva presentation slides prepared (architecture + live demo screenshots)
- [ ] GitHub repository link shared with academic guide for evaluation

---

## Dependency Map: What Blocks What

```mermaid
flowchart TD
    P0["Phase 0:\nMonorepo & Git Setup"]
    DB["Phase 1a:\nPostgreSQL + Alembic"]
    AUTH["Phase 1b:\nFastAPI Auth"]
    RUST["Phase 1c:\nRust sdlc-sandboxd"]
    IMAGES["Phase 1d:\nSandbox Docker Images"]

    GRAPH["Phase 2a:\nLangGraph StateGraph"]
    LLM["Phase 2b:\nLiteLLM Router"]
    GIT["Phase 2c:\nGit Artefact Manager"]
    AG13["Phase 2d:\nAgents 1–3 + Gates 1–4"]

    AG4["Phase 3a:\nAgent 4 + Gate 5"]
    AG5["Phase 3b:\nAgent 5 + Gate 6"]
    HITL["Phase 3c:\nGate 7 HITL"]
    AG6["Phase 3d:\nAgent 6 Release"]
    WS["Phase 3e:\nWebSocket Broker"]
    UI["Phase 3f:\nNext.js Dashboard"]

    EVALS["Phase 4:\nBenchmarks EVAL A–D"]
    FREEZE["Phase 5:\nCode Freeze & Viva"]

    P0 --> DB
    P0 --> RUST
    P0 --> IMAGES
    DB --> AUTH
    AUTH --> GRAPH
    RUST --> IMAGES
    IMAGES --> AG4
    DB --> GIT
    GRAPH --> LLM
    LLM --> AG13
    GIT --> AG13
    AG13 --> AG4
    AG4 --> AG5
    AG5 --> HITL
    HITL --> AG6
    GRAPH --> WS
    WS --> UI
    AG13 --> UI
    AG6 --> EVALS
    UI --> EVALS
    EVALS --> FREEZE
```

---

## Risk Register (Critical Risks from [13_Implementation_Roadmap.md](./13_Implementation_Roadmap.md))

| Risk | Mitigation |
|---|---|
| LLM API rate limits slow agent loops | LiteLLM fallback: Gemini → OpenAI → Ollama local |
| Docker Desktop memory issues on 8 GB RAM machine | Alpine/slim base images; Rust sandbox < 30 MB; cap sandbox container at 512 MB |
| LLM produces malformed Pydantic JSON | 2 immediate self-correction retries before charging a gate retry |
| Cyclic dependency in agent-generated `TASK-*` graph | Gate 4 topological sort catches it; routes back to Architecture Agent |
| Integration failures at E2E | Daily PR merges; feature flags to skip unfinished modules during early testing |
| Team blocker > 4 hours | Immediate escalation to buddy pair partner per standup protocol |
| `max_retries` exhausted without fix | `HUMAN_ESCALATION` state freezes token spend; human resolves manually |

---

## Team Responsibility Summary

| Member | Phase 0 | Phase 1 | Phase 2 | Phase 3 | Phase 4 | Phase 5 |
|---|---|---|---|---|---|---|
| **Ajinkya** (2413) | Monorepo + compose | FastAPI auth + Rust runner | LangGraph graph + checkpointing | WebSocket hub + Gate 7 HITL | E2E runner packaging | Final deploy script |
| **Avika** (2450) | Frontend scaffold | LiteLLM test | Agents 1–3 prompts + Pydantic | Agents 4–6 + UI (Pipeline, Approval, Logs) | Traceability graph UI | Viva demo walkthrough |
| **Samruddhi** (2467) | Git conventions | Gate models | Gates 1–4 validators + DAG scheduler | Gates 5–6 + secret scanner | Black Book compilation | Viva slides |
| **Vaiza** (2528) | Docker compose | PostgreSQL + Alembic | Git versioning + SHA-256 | Traceability SQL engine + pytest integration | EVAL-A..D benchmarks + KPI calculation | Final documentation check |

---

## Document Navigation

- See [13_Implementation_Roadmap.md](./13_Implementation_Roadmap.md) for the sprint calendar and daily team ownership.
- See [11_Testing_and_Evaluation.md](./11_Testing_and_Evaluation.md) for detailed test suites and empirical evaluation KPIs.
- See [15_Learning_Plan.md](./15_Learning_Plan.md) for the parallelized team upskilling schedule.
