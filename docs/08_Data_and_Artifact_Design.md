# 08 — Data and Artefact Design

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-08` |
| **Version** | `1.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `Architecture.jpeg`, `Workflow.jpeg`, `Report SPI-1.pdf` (pp. 11–12, §5.3, §6.4) |
| **Primary Owner** | Gupta Vaiza Babulal (Roll No. 2528) & Furange Ajinkya Nitesh (Roll No. 2413) |

---

## 1. Dual-Store Persistence Strategy

To support fast relational queries (traceability matrices, workflow monitoring, audit trails) alongside immutable document/source versioning, the **Data & Shared Context Layer** combines two synchronized storage backends:

1. **PostgreSQL (Relational Metadata, Workflow State & Traceability Graph):**
   - Managed via **SQLAlchemy 2.x (Async)** + **Alembic** database migrations (`backend/alembic/`).
   - Stores users, projects, workflow runs, LangGraph checkpoints, parsed requirements, ADRs, work items, test cases, validation gate outcomes, traceability edges, sandbox metrics, LLM telemetry, and append-only audit logs.
2. **Shared Artefact Repository (Local Filesystem + Git Repository):**
   - Each project workspace resides under a configured root directory (e.g., `/var/sdlc/workspaces/{project_id}/`), initialized as an independent Git repository.
   - Every generated document, schema, code module, test file, log, and release package is committed cleanly and indexed in PostgreSQL's `artefacts` table with `version`, `sha256_checksum`, `file_path`, and `git_commit_sha`.

---

## 2. Entity-Relationship Diagram (PostgreSQL)

```mermaid
erDiagram
    USERS ||--o{ PROJECTS : "owns"
    USERS ||--o{ HUMAN_APPROVALS : "reviews"
    PROJECTS ||--o{ PROJECT_RUNS : "executes"
    PROJECT_RUNS ||--o{ ARTEFACTS : "produces"
    PROJECT_RUNS ||--o{ REQUIREMENTS : "defines"
    PROJECT_RUNS ||--o{ ARCHITECTURE_DECISIONS : "records"
    PROJECT_RUNS ||--o{ WORK_ITEMS : "schedules"
    PROJECT_RUNS ||--o{ TEST_CASES : "executes"
    PROJECT_RUNS ||--o{ TRACEABILITY_LINKS : "tracks"
    PROJECT_RUNS ||--o{ VALIDATION_GATES : "evaluates"
    PROJECT_RUNS ||--o{ HUMAN_APPROVALS : "requires"
    PROJECT_RUNS ||--o{ SANDBOX_EXECUTIONS : "runs"
    PROJECT_RUNS ||--o{ LLM_INVOCATIONS : "consumes"
    PROJECT_RUNS ||--o{ AUDIT_LOGS : "logs"

    ARTEFACTS ||--o{ SANDBOX_EXECUTIONS : "captures logs"
    WORK_ITEMS ||--o{ SANDBOX_EXECUTIONS : "runs inside"
    ARTEFACTS ||--o{ TEST_CASES : "evidence"

    USERS {
        uuid id PK
        string email UK
        string full_name
        string password_hash
        string role
        datetime created_at
    }

    PROJECTS {
        uuid id PK
        uuid owner_id FK
        string title
        text vision_statement
        string target_stack
        jsonb llm_config
        string workspace_path
        string status
        datetime created_at
    }

    PROJECT_RUNS {
        uuid id PK
        uuid project_id FK
        int run_number
        string thread_id UK
        string current_stage
        string status
        string head_commit_sha
        jsonb metrics_summary
        datetime started_at
        datetime completed_at
    }

    ARTEFACTS {
        uuid id PK
        uuid run_id FK
        string artefact_type
        string name
        int version
        string file_path
        string git_commit_sha
        string sha256_checksum
        string produced_by_agent
        boolean is_latest
        jsonb metadata_json
        datetime created_at
    }

    REQUIREMENTS {
        uuid id PK
        uuid run_id FK
        string req_code
        string goal_code
        string req_type
        string title
        text description
        string priority
        jsonb acceptance_criteria
    }

    ARCHITECTURE_DECISIONS {
        uuid id PK
        uuid run_id FK
        string adr_code
        string title
        text decision
        text rationale
        jsonb alternatives
    }

    WORK_ITEMS {
        uuid id PK
        uuid run_id FK
        string task_code
        string title
        string target_language
        jsonb target_files
        jsonb depends_on
        string status
        int retry_count
        string commit_sha
    }

    TEST_CASES {
        uuid id PK
        uuid run_id FK
        string tc_code
        string req_code
        string ac_code
        string task_code
        string title
        string test_type
        string status
        int duration_ms
        uuid evidence_artefact_id FK
    }

    TRACEABILITY_LINKS {
        uuid id PK
        uuid run_id FK
        string source_type
        string source_code
        string relationship
        string target_type
        string target_code
        datetime created_at
    }

    VALIDATION_GATES {
        uuid id PK
        uuid run_id FK
        int gate_number
        string gate_name
        string stage
        string status
        int attempt_number
        jsonb checks_json
        jsonb failure_evidence
        datetime evaluated_at
    }

    HUMAN_APPROVALS {
        uuid id PK
        uuid run_id FK
        uuid reviewer_id FK
        string decision
        text comments
        string target_rework_stage
        datetime decided_at
    }

    SANDBOX_EXECUTIONS {
        uuid id PK
        uuid run_id FK
        string task_code
        string container_id
        string runtime_profile
        string command_name
        int exit_code
        int duration_ms
        float peak_memory_mb
        uuid log_artefact_id FK
        datetime started_at
    }

    LLM_INVOCATIONS {
        uuid id PK
        uuid run_id FK
        string agent_name
        string provider
        string model_name
        int prompt_tokens
        int completion_tokens
        int latency_ms
        float cost_usd
        datetime created_at
    }

    AUDIT_LOGS {
        uuid id PK
        uuid run_id FK
        string actor_type
        string actor_id
        string action
        string entity_type
        string entity_id
        jsonb details_json
        datetime created_at
    }
```

---

## 3. Core PostgreSQL Table Specifications & Indexing

### 3.1 `projects` & `project_runs`
- **`projects`**:
  - `id` (`UUID`, PK), `owner_id` (`UUID`, FK $\rightarrow$ `users.id`), `title` (`VARCHAR(200)`), `vision_statement` (`TEXT`), `target_stack` (`ENUM('python', 'rust', 'python+rust')`), `llm_config` (`JSONB` — stores provider/model selections, never plaintext API keys), `workspace_path` (`VARCHAR(500)`), `status` (`ENUM('CREATED', 'ACTIVE', 'ARCHIVED')`).
- **`project_runs`**:
  - Supports multiple runs/re-evaluations per project (`run_number` unique per `project_id`).
  - `thread_id` (`VARCHAR(128)`, unique, indexed) connects directly to LangGraph's `AsyncPostgresSaver` checkpoints.
  - `current_stage`: `INITIATION`, `BUSINESS_ANALYSIS`, `REQUIREMENTS`, `ARCHITECTURE`, `IMPLEMENTATION`, `QUALITY_ENGINEERING`, `HUMAN_APPROVAL`, `RELEASE`, `HUMAN_ESCALATION`, `COMPLETED`, `ABORTED`.

### 3.2 `artefacts` (Versioned Repository Index)
- **Unique Constraint:** `UNIQUE (run_id, artefact_type, name, version)` guarantees monotonic immutable revisions.
- **Partial Index:** `CREATE INDEX ix_artefacts_latest ON artefacts (run_id, artefact_type) WHERE is_latest = TRUE;` enables fast lookup of active upstream inputs for any agent.
- **Standard `artefact_type` Enum Values:**
  `PROJECT_BRIEF`, `BRD_MD`, `BRD_JSON`, `SRS_MD`, `REQUIREMENTS_JSON`, `ARCH_MD`, `ARCH_JSON`, `OPENAPI_SPEC`, `ADR_MD`, `SOURCE_COMMIT`, `UNIT_TEST_REPORT`, `QA_TEST_SUITE`, `VERIFICATION_EVIDENCE`, `DEFECT_REPORT`, `SANDBOX_LOG`, `RELEASE_MANIFEST`, `RELEASE_PACKAGE`, `RELEASE_NOTES`.

### 3.3 `traceability_links` (Linked-Chain Graph Model)
Implements the exact linked-chain model from `Report SPI-1.pdf` (Page 12):

| `source_type` | `relationship` | `target_type` | Example Edge |
|---|---|---|---|
| `GOAL` | `refined_by` | `REQ` | `GOAL-01 -> REQ-001` |
| `REQ` | `derived_into` | `ADR` | `REQ-001 -> ADR-01` |
| `ADR` | `implemented_by` | `TASK` | `ADR-01 -> TASK-05` |
| `REQ` | `implemented_by` | `TASK` | `REQ-001 -> TASK-05` |
| `TASK` | `implemented_in` | `COMMIT` | `TASK-05 -> a1b2c3d` |
| `COMMIT` | `verified_by` | `TC` | `a1b2c3d -> TC-12` |
| `REQ` | `verified_by` | `TC` | `REQ-001 -> TC-12` |
| `TC` | `produces` | `EVIDENCE` | `TC-12 -> EV-12` |

- **Composite Index:** `(run_id, source_type, source_code)` and `(run_id, target_type, target_code)` enable millisecond bidirectional graph traversal from any requirement or commit.

### 3.4 `audit_logs` (Append-Only Governance Trail)
- Records immutable operational events: `PROJECT_CREATED`, `STAGE_TRANSITION`, `ARTEFACT_STORED`, `GATE_EVALUATED`, `SANDBOX_EXECUTED`, `HUMAN_DECISION_SUBMITTED`, `WORKFLOW_ESCALATED`, `RELEASE_PACKAGED`.
- Application database permissions disallow `UPDATE` and `DELETE` on `audit_logs`.

---

## 4. Shared Artefact Repository Filesystem & Git Layout

Every project workspace follows a deterministic directory layout managed by the platform's Git Tool Gateway:

```text
/var/sdlc/workspaces/{project_id}/
├── .git/                           # Local Git repository tracking every stage revision
├── .sdlc/
│   ├── brief.json                  # Phase 1: Project Brief
│   └── run_{run_number}_meta.json  # Run configuration snapshot
├── docs/
│   ├── brd.md                      # Phase 2: Business Requirements Document
│   ├── brd.json
│   ├── srs.md                      # Phase 3: Software Requirements Specification
│   ├── requirements.json
│   ├── architecture.md             # Phase 4: Solution Architecture + Mermaid diagrams
│   ├── architecture.json
│   └── adrs/
│       ├── ADR-01.md
│       └── ADR-02.md
├── contracts/
│   └── openapi.yaml                # Interface / API contracts (or interface_spec.json)
├── src/                            # Phase 5: Generated Python and/or Rust source code
│   └── ...                         # (e.g., app/ for Python, crates/ or src/main.rs for Rust)
├── pyproject.toml / Cargo.toml     # Target project manifests
├── tests/
│   ├── unit/                       # Developer unit tests (Implementation Agent)
│   └── qa/                         # Independent acceptance & integration tests (Quality Agent)
├── reports/
│   ├── test_report.md              # Phase 6: Human-readable QA verification report
│   ├── verification_evidence.json  # Structured TC-* pass/fail & assertion metrics
│   ├── defect_report.json          # Structured defect diagnostics (when failures occur)
│   └── logs/                       # Raw sandbox stdout/stderr logs
└── release/                        # Phase 7: Post-Approval Release Package
    ├── Dockerfile
    ├── docker-compose.yml
    ├── .env.example
    ├── RELEASE_NOTES.md
    ├── release_manifest.json
    └── release_package_v1.0.0.tar.gz
```

### 4.1 Git Commit & Tagging Conventions
- Each workflow run operates on branch `run/{run_number}` branched from `main`.
- Automated commits performed by the platform use structured commit messages:
  - `docs(brd): generate business requirements v1 [run-1]`
  - `docs(srs): baseline requirements REQ-001..REQ-006 [run-1]`
  - `feat(TASK-05): implement user login endpoint [REQ-001] [ADR-01]`
  - `test(QA): add verification suite TC-12..TC-21 [run-1]`
  - `chore(release): package verified release v1.0.0 [run-1]`
- Upon Gate 7 approval and Release completion, `run/{run_number}` fast-forwards or merges to `main` and creates annotated tag `v1.0.0-run{run_number}`.

---

## 5. Canonical Artefact JSON Schemas (Selected Contracts)

### 5.1 `requirements.json` (Requirements Engineering Agent)
```json
{
  "schema_version": "1.0",
  "project_id": "proj-9f31",
  "functional_requirements": [
    {
      "req_id": "REQ-001",
      "parent_goal_id": "GOAL-01",
      "title": "Customer Feedback Submission",
      "description": "Authenticated or guest users can submit structured feedback with rating (1-5) and comment.",
      "priority": "MUST"
    }
  ],
  "non_functional_requirements": [
    {
      "nfr_id": "NFR-001",
      "category": "performance",
      "description": "POST /api/feedback responds within 200ms at p95 under nominal local load.",
      "measurable_target": "p95 < 200ms"
    }
  ],
  "acceptance_criteria": [
    {
      "ac_id": "AC-001",
      "req_id": "REQ-001",
      "given": "A valid feedback payload with rating 5 and message",
      "when": "POST /api/feedback is submitted",
      "then": "HTTP 201 is returned with persisted feedback ID and timestamp",
      "verification_method": "api"
    }
  ]
}
```

### 5.2 `verification_evidence.json` (Quality Engineering Agent)
```json
{
  "schema_version": "1.0",
  "run_id": "run-1",
  "tested_commit_sha": "a1b2c3d4e5f6",
  "overall_status": "PASS",
  "requirement_coverage_pct": 100.0,
  "test_cases": [
    {
      "tc_id": "TC-12",
      "req_id": "REQ-001",
      "ac_id": "AC-001",
      "task_id": "TASK-05",
      "title": "Verify feedback submission returns 201 and persists record",
      "test_type": "api",
      "status": "PASS",
      "duration_ms": 142
    }
  ],
  "defects": []
}
```

---

## 6. Document Navigation

- Proceed to [09_API_Specification.md](./09_API_Specification.md) for the FastAPI REST and WebSocket endpoints exposing this data model.
- Proceed to [10_Execution_and_Security.md](./10_Execution_and_Security.md) for Rust + Docker sandbox isolation and security enforcement.
