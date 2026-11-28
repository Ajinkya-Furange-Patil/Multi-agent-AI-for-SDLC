# 07 — Orchestration Design (LangGraph & Workflow Engine)

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-07` |
| **Version** | `1.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `Architecture.jpeg`, `Workflow.jpeg`, `Report SPI-1.pdf` (§2.4, §5.2, §6.3) |
| **Primary Owner** | Furange Ajinkya Nitesh (Roll No. 2413) & Pawar Avika Vinod (Roll No. 2450) |

---

## 1. Orchestration Philosophy

In this platform, **LangGraph** functions as the deterministic control plane governing how the six specialist AI agents execute, validate outputs, schedule dependent work items, handle failures, and pause for human approval.

Unlike unconstrained multi-agent group chats—where agents can drift off-topic, repeat work, or enter unbounded loops—our LangGraph orchestrator enforces:
1. **Explicit Typed Graph State (`SDLCState`):** Every node reads pinned artefact references and writes structured updates through deterministic reducers.
2. **Gate-Protected Edges:** No downstream agent node is reachable except through a conditional router following a Validation Gate node.
3. **Durable PostgreSQL Checkpointing:** Using `AsyncPostgresSaver`, every state transition is persisted to PostgreSQL, enabling pause/resume across server restarts and deterministic inspection.
4. **Native Human-in-the-Loop (HITL) Interrupts:** LangGraph `interrupt()` suspends execution cleanly at **Gate 7 (Human Approval)** and during **Retry Escalations**, resuming via `Command(resume=...)` once the user submits a decision on the Next.js dashboard.
5. **DAG Task Loop for Implementation:** Within Phase 5, the orchestrator iterates through dependency-ordered work items (`TASK-*`), ensuring blocked tasks wait until prerequisite modules pass Gate 5.

---

## 2. Canonical LangGraph `StateGraph` Topology

```mermaid
flowchart TD
    START(["START"]) --> N_INIT["initiate_project\n(Create ProjectBrief + Git Repo)"]
    N_INIT --> G1{"gate_1_vision"}
    G1 -->|"PASS"| N_BA["run_business_analyst\n(Agent 1: BRD)"]
    G1 -->|"FAIL"| N_ESC["human_escalation"]

    N_BA --> G2{"gate_2_brd"}
    G2 -->|"PASS"| N_REQ["run_requirements_engineer\n(Agent 2: SRS & REQ-*)"]
    G2 -->|"RETRY"| N_BA
    G2 -->|"ESCALATE"| N_ESC

    N_REQ --> G3{"gate_3_srs"}
    G3 -->|"PASS"| N_ARCH["run_solution_architect\n(Agent 3: Arch, ADR-*, TASK-*)"]
    G3 -->|"RETRY"| N_REQ
    G3 -->|"ESCALATE"| N_ESC

    N_ARCH --> G4{"gate_4_architecture"}
    G4 -->|"PASS"| N_SCHED["schedule_next_task\n(Topological DAG Selector)"]
    G4 -->|"RETRY"| N_ARCH
    G4 -->|"ESCALATE"| N_ESC

    N_SCHED -->|"Task Ready"| N_IMPL["run_implementation_agent\n(Agent 4: Code + Sandbox Build)"]
    N_SCHED -->|"All Tasks Done"| N_QA["run_quality_agent\n(Agent 5: Tests & Evidence)"]

    N_IMPL --> G5{"gate_5_build_lint"}
    G5 -->|"PASS (Task Done)"| N_SCHED
    G5 -->|"RETRY (Build/Lint Fail)"| N_IMPL
    G5 -->|"ESCALATE"| N_ESC

    N_QA --> G6{"gate_6_verification"}
    G6 -->|"PASS (All TC-* Pass)"| N_HITL["human_approval_gate\n(LangGraph interrupt)"]
    G6 -->|"FAIL: Code Defect"| N_SCHED
    G6 -->|"FAIL: Design Defect"| N_ARCH
    G6 -->|"ESCALATE"| N_ESC

    N_HITL --> G7{"gate_7_human_decision"}
    G7 -->|"APPROVE"| N_REL["run_release_devops\n(Agent 6: Package & Smoke)"]
    G7 -->|"REJECT -> Impl"| N_SCHED
    G7 -->|"REJECT -> Reqs"| N_REQ

    N_REL --> END_OK(["END: COMPLETED"])
    N_ESC -->|"User Resume / Override"| N_SCHED
    N_ESC -->|"User Abort"| END_ABORT(["END: ABORTED"])
```

---

## 3. Shared Graph State Contract (`SDLCState`)

All LangGraph nodes share a strongly typed state structure (`TypedDict` / Pydantic model). **Important:** Large file contents (source files, lengthy logs) are **never** stuffed verbatim into graph state; only lightweight metadata, statuses, and artefact references (`artefact_id`, `version`, `file_path`, `git_commit_sha`) reside in `SDLCState` to prevent token bloat and oversized checkpoint rows.

```python
from typing import Annotated, Any, Literal, TypedDict
from operator import add

StageName = Literal[
    "INITIATION",
    "BUSINESS_ANALYSIS",
    "REQUIREMENTS",
    "ARCHITECTURE",
    "IMPLEMENTATION",
    "QUALITY_ENGINEERING",
    "HUMAN_APPROVAL",
    "RELEASE",
    "HUMAN_ESCALATION",
    "COMPLETED",
    "ABORTED",
]

class ArtefactPointer(TypedDict):
    artefact_id: str
    artefact_type: str       # e.g. "BRD", "SRS", "ARCH_DOC", "OPENAPI", "SOURCE_COMMIT", "QA_REPORT", "RELEASE_PKG"
    version: int
    file_path: str
    git_commit_sha: str | None
    sha256: str

class TaskStateItem(TypedDict):
    task_id: str             # e.g. "TASK-05"
    title: str
    target_language: Literal["python", "rust"]
    depends_on: list[str]
    req_ids: list[str]
    adr_ids: list[str]
    status: Literal["PENDING", "BLOCKED", "IN_PROGRESS", "IMPLEMENTED", "VERIFIED", "FAILED"]
    retry_count: int
    commit_sha: str | None

class FailureFeedback(TypedDict):
    source_gate: str         # e.g. "GATE_6"
    target_stage: StageName
    affected_task_ids: list[str]
    summary: str
    diagnostics: list[str]   # Structured stderr excerpts, failing TC IDs, schema errors

class SDLCState(TypedDict):
    project_id: str
    run_id: str
    thread_id: str           # LangGraph checkpoint key: f"{project_id}:{run_id}"
    target_stack: Literal["python", "rust", "python+rust"]
    llm_profile: dict[str, Any]
    current_stage: StageName
    workspace_path: str
    current_commit_sha: str | None

    # Pinned latest artefact pointers keyed by artefact_type
    artefact_refs: dict[str, ArtefactPointer]

    # Work item DAG state
    work_items: dict[str, TaskStateItem]
    active_task_id: str | None

    # Governance, retries, and feedback
    retry_counts: dict[str, int]        # Keyed by stage or task_id
    max_retries: int                    # Default: 3
    last_gate_result: dict[str, Any] | None
    pending_feedback: FailureFeedback | None
    human_decision: dict[str, Any] | None

    # Append-only concise orchestration timeline events
    events: Annotated[list[dict[str, Any]], add]
```

---

## 4. Node, Gate & Conditional Router Semantics

### 4.1 Agent Registry & Invocation Wrapper
Every agent node invokes a unified `execute_agent_node(role, state)` wrapper responsible for:
1. Updating `project_runs.current_stage` in PostgreSQL and emitting a `STAGE_STARTED` WebSocket event.
2. Assembling an isolated `AgentInvocationContext` from `artefact_refs` (reading pinned files from disk/Git).
3. Calling the agent's LangChain/LiteLLM pipeline with retry/fallback handling.
4. Persisting produced files to Git + PostgreSQL (`artefacts`, `traceability_links`, `llm_invocations`, `audit_logs`).
5. Returning updated `artefact_refs` and clearing `pending_feedback` once consumed.

### 4.2 Work Item DAG Scheduler (`schedule_next_task`)
Inside Phase 5 (`IMPLEMENTATION`), `schedule_next_task` implements deterministic topological selection over `state["work_items"]`:
1. Scan all tasks: if `pending_feedback` flags specific `affected_task_ids` from Gate 6 QA failures, reset those tasks to `PENDING` (preserving `retry_count`) and mark downstream dependents as needing re-verification.
2. Mark any `PENDING` task whose `depends_on` items are all in `{"IMPLEMENTED", "VERIFIED"}` as runnable; otherwise keep `BLOCKED`.
3. Select the next runnable task deterministically by topological order + numeric ID (`TASK-01` before `TASK-02`), set `active_task_id`, and transition to `run_implementation_agent`.
4. If no tasks remain in `PENDING`/`BLOCKED`/`IN_PROGRESS`/`FAILED`, set `active_task_id = None` and transition to `run_quality_agent`.
5. **Deadlock Guard:** If `BLOCKED` tasks exist with zero runnable tasks (e.g., an upstream task failed), transition immediately to `human_escalation`.

### 4.3 Validation Gate Rules (`gate_1` through `gate_7`)

| Gate Node | Deterministic Checks Executed | On `PASS` | On `FAIL` (within `retry_counts <= max_retries`) | On Retry Exhaustion |
|---|---|---|---|---|
| `gate_1_vision` | Vision length >= 20 chars; valid `target_stack`; Git workspace initialized. | `run_business_analyst` | N/A (user input error -> fail immediately) | `human_escalation` |
| `gate_2_brd` | Valid `BRDOutput` JSON; >= 1 `GOAL-*`, stakeholder, scope item, metric; no `TBD`. | `run_requirements_engineer` | `run_business_analyst` with schema/completeness errors | `human_escalation` |
| `gate_3_srs` | Valid `SRSOutput`; every `REQ-*` maps to a `GOAL-*` and >= 1 `AC-*`; unique IDs. | `run_solution_architect` | `run_requirements_engineer` with orphan/missing AC report | `human_escalation` |
| `gate_4_architecture` | Valid `ArchitectureOutput`; 100% `REQ-*` covered by `ADR-*` & `TASK-*`; acyclic DAG; valid paths; OpenAPI parses. | `schedule_next_task` | `run_solution_architect` with DAG/coverage diagnostics | `human_escalation` |
| `gate_5_build_lint` | Non-empty Git commit; Rust sandbox build (`cargo check`/`py_compile`) + linter (`clippy`/`ruff`) + smoke unit tests return `exit_code == 0`. | `schedule_next_task` (task -> `IMPLEMENTED`) | `run_implementation_agent` with compiler/lint stderr | `human_escalation` |
| `gate_6_verification` | 100% `REQ-*` & `AC-*` mapped to `TC-*`; all `TC-*` `PASS`; zero critical security/lint issues. | `human_approval_gate` | Route by `root_cause_stage`: `IMPLEMENTATION` (`schedule_next_task`) or `ARCHITECTURE` (`run_solution_architect`) | `human_escalation` |
| `gate_7_human_decision` | Evaluates `human_decision["action"]`: `APPROVE`, `REJECT_IMPL`, or `REJECT_REQS`. | `run_release_devops` | `schedule_next_task` or `run_requirements_engineer` with reviewer comments | N/A (human-controlled) |

---

## 5. Persistence, Checkpointing & HITL Resume Flow

### 5.1 PostgreSQL Checkpointer Setup
LangGraph compiles the graph with `AsyncPostgresSaver(pool)` backed by dedicated LangGraph checkpoint tables (`checkpoints`, `checkpoint_blobs`, `checkpoint_writes`) in the same PostgreSQL database (separate schema or prefixed tables from application domain models).

- **Thread Identity:** Every workflow execution run uses `config = {"configurable": {"thread_id": f"{project_id}:{run_id}"}}`.
- **Crash Recovery:** On backend startup, FastAPI queries `project_runs WHERE status = 'RUNNING'` and can resume or mark interrupted runs cleanly from their last persisted checkpoint without losing prior agent outputs.

### 5.2 Human-in-the-Loop (`interrupt` & `Command`) Sequence
1. When Gate 6 passes, `human_approval_gate` calls LangGraph's `interrupt(payload)` containing:
   - Summary of verified `REQ-*` coverage, passing `TC-*` count, commit SHA, and links to BRD/SRS/Arch/Test Report artefacts.
2. FastAPI catches the suspended interrupt state, updates `project_runs.status = 'AWAITING_APPROVAL'`, and broadcasts an `APPROVAL_REQUIRED` WebSocket event to the dashboard.
3. Execution stops consuming compute or LLM tokens indefinitely while waiting for the user.
4. When the operator clicks **Approve** or **Request Rework** in the UI (`POST /api/v1/projects/{id}/approve`), FastAPI invokes:
   ```python
   await graph.ainvoke(
       Command(resume={"action": decision.action, "comments": decision.comments, "reviewer_id": user.id}),
       config={"configurable": {"thread_id": thread_id}},
   )
   ```
5. `gate_7_human_decision` inspects the resumed payload, writes a `human_approvals` record and `audit_logs` entry, and routes to Release or rework.

---

## 6. Recovery, Rate-Limit & Exception Handling Policy

| Failure Category | Detection Mechanism | Orchestrator Recovery Action |
|---|---|---|
| **LLM Transient Error / Rate Limit (`429`, `503`, timeout)** | LiteLLM / LangChain exception interceptor | Exponential backoff (`2s, 4s, 8s`, max 3 attempts), followed by automatic provider fallback if configured (e.g., Gemini $\rightarrow$ OpenAI $\rightarrow$ local Ollama). |
| **Malformed Structured Output** | Pydantic `ValidationError` | Append exact JSON schema validation error to prompt and perform up to 2 immediate self-correction repairs before charging a stage gate retry. |
| **Docker Sandbox Timeout / OOM** | Rust Sandbox Supervisor returns `TIMEOUT` / `OOM_KILLED` | Mark sandbox execution failed, surface resource usage metrics in `FailureFeedback`, and retry Implementation with diagnostic note (or escalate if repeated). |
| **Infinite Rework Loop Prevention** | `retry_counts[key] >= max_retries` | Hard circuit breaker transitions graph into `human_escalation`, preventing runaway API billing. |
| **Cancelled / Aborted Run** | User clicks `Cancel` on dashboard (`CANCEL_REQUESTED` flag) | Orchestrator checks cancellation token at every node boundary, destroys any active sandbox container via Rust supervisor, and marks run `ABORTED`. |

---

## 7. Document Navigation

- Proceed to [08_Data_and_Artifact_Design.md](./08_Data_and_Artifact_Design.md) for the complete PostgreSQL database ERD, table definitions, Git artefact layout, and JSON payload contracts.
- Proceed to [09_API_Specification.md](./09_API_Specification.md) for how FastAPI triggers and streams LangGraph state.
