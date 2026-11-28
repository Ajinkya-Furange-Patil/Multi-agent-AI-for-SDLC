# 09 — Backend API Specification

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-09` |
| **Version** | `1.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `Architecture.jpeg`, `Workflow.jpeg`, `Report SPI-1.pdf` (§6.6) |
| **Primary Owner** | Furange Ajinkya Nitesh (Roll No. 2413) & Pawar Avika Vinod (Roll No. 2450) |

---

## 1. API Layer Overview

The **Python API Service Layer** is implemented using **FastAPI** (Python 3.10+, ASGI via Uvicorn, Pydantic v2). It serves as the sole gateway between the **Next.js Observability Dashboard** and the **LangGraph Orchestrator**, **PostgreSQL/Git Artefact Repository**, and **Rust Sandbox Supervisor**.

- **Base URL:** `http://localhost:8000/api/v1` (REST) | `ws://localhost:8000/ws` (WebSockets)
- **OpenAPI / Swagger Interactive Docs:** `GET /docs` and `GET /openapi.json`
- **Content Negotiation:** `application/json; charset=utf-8` (except ZIP export `application/zip` and raw log/file downloads)
- **Authentication:** Bearer **JWT** (`Authorization: Bearer <access_token>`) on all protected REST routes; token query/subprotocol authentication on WebSocket handshakes.

---

## 2. Authentication & Session Endpoints (`/api/v1/auth`)

| Method | Endpoint | Auth Required | Description |
|---|---|---|---|
| `POST` | `/api/v1/auth/register` | No (or Admin-gated) | Register a new operator/reviewer account (`argon2id`/`bcrypt` password hash). |
| `POST` | `/api/v1/auth/login` | No | Verify credentials and issue short-lived `access_token` (30m) + `refresh_token` (7d). |
| `POST` | `/api/v1/auth/refresh` | Refresh Token | Exchange a valid refresh token for a fresh access token. |
| `GET` | `/api/v1/auth/me` | Bearer JWT | Return current authenticated user profile (`id`, `email`, `full_name`, `role`). |

### Example: `POST /api/v1/auth/login`
```json
// Request
{
  "email": "ajinkya@vbpoly.edu.in",
  "password": "StrongPassword!2026"
}

// Response 200 OK
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer",
  "expires_in": 1800,
  "user": {
    "id": "usr-2413",
    "email": "ajinkya@vbpoly.edu.in",
    "full_name": "Furange Ajinkya Nitesh",
    "role": "PROJECT_OWNER"
  }
}
```

---

## 3. Project & Lifecycle Control Endpoints (`/api/v1/projects`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/projects` | Create a new project from a product vision, target stack (`python`, `rust`, `python+rust`), and LLM profile. |
| `GET` | `/api/v1/projects` | List owned/accessible projects with pagination and status filtering (`?status=ACTIVE&limit=20`). |
| `GET` | `/api/v1/projects/{project_id}` | Fetch project metadata, active run status, and summary KPIs. |
| `DELETE` | `/api/v1/projects/{project_id}` | Archive or soft-delete a project (cancels active runs safely). |
| `POST` | `/api/v1/projects/{project_id}/runs` | Start a new LangGraph lifecycle execution run for the project. |
| `GET` | `/api/v1/projects/{project_id}/runs` | List historical and current runs for the project. |

### Example: `POST /api/v1/projects`
```json
// Request
{
  "title": "Customer Feedback Service",
  "vision_statement": "Build a REST service allowing users to submit structured product feedback (1-5 rating and comments) and enabling admins to list and filter feedback.",
  "target_stack": "python+rust",
  "llm_config": {
    "default_provider": "gemini",
    "default_model": "gemini-2.5-flash",
    "fallback_provider": "ollama",
    "fallback_model": "qwen2.5-coder:7b",
    "agent_overrides": {
      "solution_architect": { "provider": "openai", "model": "gpt-4o" }
    }
  }
}

// Response 201 Created
{
  "id": "proj-9f31",
  "title": "Customer Feedback Service",
  "target_stack": "python+rust",
  "status": "CREATED",
  "workspace_path": "/var/sdlc/workspaces/proj-9f31",
  "created_at": "2026-12-10T10:15:00Z"
}
```

---

## 4. Workflow Execution, Gates & Human Approval (`/api/v1/runs`)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/runs/{run_id}` | Retrieve full `SDLCState` summary: `current_stage`, `status`, active agent, retry counts, and timings. |
| `POST` | `/api/v1/runs/{run_id}/pause` | Request graceful pause after current node completes. |
| `POST` | `/api/v1/runs/{run_id}/resume` | Resume a paused or checkpoint-interrupted workflow run. |
| `POST` | `/api/v1/runs/{run_id}/cancel` | Abort workflow, terminate active Docker sandbox containers, and mark run `ABORTED`. |
| `GET` | `/api/v1/runs/{run_id}/tasks` | List all decomposed work items (`TASK-*`) with dependencies, target language, status, and commit SHAs. |
| `GET` | `/api/v1/runs/{run_id}/gates` | Retrieve all Validation Gate evaluations (`GATE_1`..`GATE_7`), checklist criteria, and failure evidence. |
| `POST` | `/api/v1/runs/{run_id}/approve` | Submit Human Approval decision at Gate 7 (`APPROVE` or `REJECT` with target rework stage & comments). |

### Example: `POST /api/v1/runs/{run_id}/approve`
```json
// Request (Approve)
{
  "action": "APPROVE",
  "comments": "All 6 acceptance criteria verified; test coverage is 94%. Proceed to Release packaging."
}

// Request (Reject back to Implementation)
{
  "action": "REJECT",
  "target_rework_stage": "IMPLEMENTATION",
  "comments": "Feedback endpoint needs rate limiting and input length validation <= 500 chars."
}

// Response 200 OK
{
  "run_id": "run-1",
  "approval_id": "appr-01",
  "decision": "APPROVE",
  "resumed_to_stage": "RELEASE",
  "decided_at": "2026-12-10T10:42:18Z"
}
```

---

## 5. Artefacts, Traceability & Metrics Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/runs/{run_id}/artefacts` | List all artefacts produced in the run (`?type=SRS_MD&latest_only=true`). |
| `GET` | `/api/v1/artefacts/{artefact_id}` | Get artefact metadata (`version`, `sha256`, `git_commit_sha`, `produced_by_agent`). |
| `GET` | `/api/v1/artefacts/{artefact_id}/content` | Fetch raw text/JSON/Markdown content of the pinned artefact version. |
| `GET` | `/api/v1/artefacts/{artefact_id}/diff?compare_to={other_id}` | Return unified diff between two artefact versions (e.g., `v1` vs `v2` after rework). |
| `GET` | `/api/v1/runs/{run_id}/export` | Stream complete project bundle (docs, code, test reports, release package, traceability CSV) as `.zip`. |
| `GET` | `/api/v1/runs/{run_id}/traceability` | Return complete linked-chain graph (`nodes` + `edges`: `REQ -> ADR -> TASK -> Commit -> TC -> Evidence`). |
| `GET` | `/api/v1/runs/{run_id}/traceability/coverage` | Compute coverage metrics (`req_total`, `req_verified`, `coverage_pct`, `orphan_reqs`). |
| `GET` | `/api/v1/runs/{run_id}/metrics` | Return LLM token/cost breakdown by agent, sandbox run durations, retry counts, and evaluation KPIs. |
| `GET` | `/api/v1/runs/{run_id}/audit-logs` | Paginated immutable governance audit log stream for the run. |
| `GET` | `/api/v1/system/health` | Liveness and dependency readiness (`postgres`, `rust_sandboxd`, `docker_daemon`). |
| `GET` | `/api/v1/system/llm-providers` | List configured provider availability (without exposing API secret values). |

### Example: `GET /api/v1/runs/{run_id}/traceability/coverage`
```json
{
  "run_id": "run-1",
  "total_requirements": 4,
  "mapped_to_architecture": 4,
  "mapped_to_tasks": 4,
  "implemented_in_commits": 4,
  "verified_by_passing_tests": 4,
  "traceability_coverage_pct": 100.0,
  "orphan_requirements": []
}
```

---

## 6. Real-Time WebSocket Event Protocol

The Next.js dashboard opens a persistent WebSocket connection per active project:

- **Endpoint:** `ws://localhost:8000/ws/projects/{project_id}?token=<jwt_access_token>&since_seq=0`
- **Keepalive:** Server sends `{"event_type": "PING"}` every `25s`; client responds with `PONG` (or relies on standard WebSocket control frames).
- **Replay Support:** Reconnecting clients pass `since_seq` to recover missed events stored in the run's recent event buffer.

### 6.1 Standard Event Envelope
```json
{
  "seq": 42,
  "event_id": "evt-88a1c",
  "timestamp": "2026-12-10T10:21:05.312Z",
  "project_id": "proj-9f31",
  "run_id": "run-1",
  "stage": "IMPLEMENTATION",
  "event_type": "SANDBOX_LOG_LINE",
  "payload": {
    "task_code": "TASK-05",
    "container_id": "c91f2a8b",
    "stream": "stdout",
    "line": "test tests::test_create_feedback ... ok"
  }
}
```

### 6.2 Event Type Catalog

| `event_type` | Emitted When | Key `payload` Fields |
|---|---|---|
| `RUN_STATUS_CHANGED` | Run starts, pauses, resumes, completes, or aborts | `old_status`, `new_status`, `stage` |
| `STAGE_STARTED` | Orchestrator enters an agent node | `stage`, `agent_name`, `attempt` |
| `AGENT_COMPLETED` | Agent finishes structured output generation | `agent_name`, `duration_ms`, `tokens_used` |
| `ARTEFACT_CREATED` | New versioned artefact stored in Repo + DB | `artefact_id`, `artefact_type`, `version`, `commit_sha` |
| `GATE_EVALUATED` | Validation Gate returns `PASS` or `FAIL` | `gate_number`, `status`, `checks`, `failure_summary` |
| `TASK_STATUS_CHANGED` | Work item changes state (`BLOCKED`/`IN_PROGRESS`/`IMPLEMENTED`/`VERIFIED`) | `task_code`, `status`, `commit_sha` |
| `SANDBOX_LOG_LINE` | Real-time build/test log chunk from Rust supervisor | `task_code`, `container_id`, `stream`, `line` |
| `APPROVAL_REQUIRED` | LangGraph pauses at Gate 7 Human Approval or Escalation | `reason`, `summary`, `gate_report_ref` |
| `WORKFLOW_ERROR` | Unrecoverable error or circuit breaker trip | `error_code`, `message`, `stage` |

---

## 7. Standardized Error Contract

All `4xx` and `5xx` HTTP errors conform to a single predictable JSON structure:

```json
{
  "error": {
    "code": "GATE_VALIDATION_REJECTED",
    "message": "Approval action cannot proceed because Gate 6 has not passed.",
    "details": {
      "run_id": "run-1",
      "current_stage": "QUALITY_ENGINEERING"
    },
    "trace_id": "req-7b19e2"
  }
}
```

| HTTP Status | Canonical `error.code` | Cause |
|---|---|---|
| `400` | `INVALID_WORKFLOW_TRANSITION` | Requested action invalid for current run state |
| `401` | `UNAUTHORIZED` | Missing, malformed, or expired JWT |
| `403` | `FORBIDDEN` | User does not own or have access to requested project |
| `404` | `RESOURCE_NOT_FOUND` | Project, run, artefact, or task ID not found |
| `409` | `CONFLICT_ACTIVE_RUN` | Attempted to start a duplicate run while one is `RUNNING` |
| `422` | `VALIDATION_ERROR` | Pydantic request schema validation failed |
| `503` | `SANDBOX_OR_LLM_UNAVAILABLE` | Rust `sdlc-sandboxd`, Docker daemon, or LLM provider unreachable |

---

## 8. Document Navigation

- Proceed to [10_Execution_and_Security.md](./10_Execution_and_Security.md) for Rust + Docker sandbox isolation and security architecture.
- Proceed to [11_Testing_and_Evaluation.md](./11_Testing_and_Evaluation.md) for testing strategy and API/eval verification.
