# 06 — Agent Specifications

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-06` |
| **Version** | `1.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `Report SPI-1.pdf` (§5.1–§5.3, p. 11 Swimlane), `Architecture.jpeg`, `Workflow.jpeg` |
| **Primary Owner** | Pawar Avika Vinod (Roll No. 2450) & Furange Ajinkya Nitesh (Roll No. 2413) |

---

## 1. Agent Design Principles & Common Contract

Unlike generic conversational bots, each of the **six specialist AI agents** in this platform is implemented as a **stateless, role-scoped execution component** invoked by the LangGraph orchestrator:

1. **Strict Input Scoping:** Agents receive an `AgentInvocationContext` containing *only* the pinned artefact IDs/versions required by their role plus any prior failure evidence on retries.
2. **Typed Structured Outputs:** Every agent returns a validated **Pydantic v2** output payload (via LangChain/LiteLLM structured output / JSON schema enforcement) alongside rendered Markdown/code files committed to the Shared Artefact Repository.
3. **Traceability Enforcement:** Every downstream agent must cite upstream identifiers (`GOAL-*`, `REQ-*`, `ADR-*`, `TASK-*`, `TC-*`) in its structured output; missing references are rejected at the Validation Gate.
4. **Least-Privilege Tool Access:** Upstream planning/design agents (Agents 1–3) have **read-only repository access and zero sandbox shell execution**, whereas Implementation, Quality, and Release agents (Agents 4–6) access only allowlisted tools inside the Rust-supervised Docker sandbox.
5. **Rework Awareness:** When re-invoked after a failed validation gate, every agent receives a `FailureFeedback` object containing failing test/validator logs and must produce `version + 1` of its artefacts without destroying prior history.

### 1.1 Agent Capability Matrix

| # | Agent ID | Official Agent Name | SDLC Phase | Allowed Tools | LLM Temperature | Max Output Retries |
|---|---|---|---|---|---|---|
| 1 | `business_analyst` | **Product & Business Analysis Agent** | Phase 2 | Repository Read, Artefact Write (`BRD`) | `0.3` | 3 |
| 2 | `requirements_engineer` | **Requirements Engineering Agent** | Phase 3 | Repository Read, Artefact Write (`SRS`) | `0.2` | 3 |
| 3 | `solution_architect` | **Solution Architecture Agent** | Phase 4 | Repository Read, Artefact Write (`Arch`, `ADR`, `Contracts`, `Tasks`) | `0.2` | 3 |
| 4 | `implementation_engineer` | **Implementation & Integration Agent** | Phase 5 | Repository Read/Write, Git Commit, Rust Sandbox (`build`, `lint`, `unit_test`) | `0.1` | 3 |
| 5 | `quality_engineer` | **Quality Engineering Agent** | Phase 6 | Repository Read, Artefact Write (`TestPlan`, `Evidence`), Rust Sandbox (`test`, `lint`) | `0.1` | 3 |
| 6 | `release_devops` | **Release & DevOps Agent** | Phase 7 | Repository Read, Artefact Write (`ReleasePkg`), Rust Sandbox (`docker_build`, `smoke`) | `0.1` | 2 |

---

## 2. Agent 1: Product & Business Analysis Agent

### 2.1 Role & Persona
Transforms an ambiguous or high-level user product vision into a rigorous, structured **Business Requirements Document (BRD)** defining why the software exists, who uses it, what outcomes define success, and what falls outside scope.

### 2.2 Inputs Consumed
- `ProjectBrief` (from Phase 1 Initiation: `title`, `vision_statement`, `target_stack`, `constraints`)
- Optional `stakeholder_notes` or domain context supplied by the project owner
- Optional `FailureFeedback` (if Gate 2 rejected a previous draft)

### 2.3 Outputs Produced (`BRDOutput`)
- **Artefact Files:** `docs/brd.md` (human-readable report) + `docs/brd.json` (machine-validated schema)
- **Structured Fields:**
  - `problem_statement`: Clear articulation of the user/business problem
  - `stakeholders`: List of `{role, needs, priority}`
  - `business_goals`: List of `{goal_id: "GOAL-01", description, priority}`
  - `scope_in` & `scope_out`: Explicit boundary lists
  - `assumptions` & `constraints`: Environmental and technical assumptions
  - `success_metrics`: Measurable KPIs `{metric_id, name, target_value}`

### 2.4 Prompt Contract & Constraints
- **System Directive:** *"You are a Principal Product & Business Analyst. Convert the raw vision into measurable business goals, stakeholder needs, and clear scope boundaries. Do NOT invent implementation code, database tables, or API paths—leave technical decisions to Architecture."*
- **Validation Gate 2 Criteria:**
  1. Valid `BRDOutput` Pydantic JSON schema.
  2. At least 1 `GOAL-*`, 1 stakeholder, 1 `scope_in`, 1 `scope_out`, and 1 measurable success metric.
  3. Zero placeholder tokens (`TODO`, `TBD`, `...`).

---

## 3. Agent 2: Requirements Engineering Agent

### 3.1 Role & Persona
Translates validated business intent (`BRD`) into an unambiguous, testable **Software Requirements Specification (SRS)** assigning immutable traceability IDs to every requirement and acceptance criterion.

### 3.2 Inputs Consumed
- `BRDOutput` (`docs/brd.json` & `docs/brd.md`, pinned version)
- `ProjectBrief.target_stack` & platform constraints
- Optional `FailureFeedback` (if Gate 3 rejected a previous SRS version)

### 3.3 Outputs Produced (`SRSOutput`)
- **Artefact Files:** `docs/srs.md` + `docs/requirements.json`
- **Structured Fields:**
  - `functional_requirements`: List of `{req_id: "REQ-001", parent_goal_id: "GOAL-01", title, description, priority: "MUST|SHOULD|COULD"}`
  - `non_functional_requirements`: List of `{nfr_id: "NFR-001", category: "security|performance|reliability|maintainability", description, measurable_target}`
  - `user_stories`: List of `{story_id: "US-01", req_ids: [...], as_a, i_want, so_that}`
  - `use_cases`: List of `{uc_id: "UC-01", actors, preconditions, main_flow, alternate_flows}`
  - `acceptance_criteria`: List of `{ac_id: "AC-001", req_id: "REQ-001", given, when, then, verification_method: "unit|api|integration|cli"}`

### 3.4 Traceability Rules & Gate 3 Criteria
- Every `REQ-*` must reference an existing `GOAL-*` from the pinned BRD.
- Every `REQ-*` must have **at least one** testable `AC-*` in Given/When/Then format.
- `req_id` values must be strictly unique (`REQ-001`, `REQ-002`, ...) and immutable across minor revisions once baselined.

---

## 4. Agent 3: Solution Architecture Agent

### 4.1 Role & Persona
Designs the complete technical blueprint from the validated SRS baseline, selecting appropriate modules for the chosen target runtime (**Python**, **Rust**, or **Python + Rust**), authoring Architecture Decision Records (`ADR-*`), defining exact API/CLI interface contracts, designing data schemas, and decomposing implementation into dependency-ordered work items (`TASK-*`).

### 4.2 Inputs Consumed
- `SRSOutput` (`docs/requirements.json`, `docs/srs.md`)
- `ProjectBrief.target_stack` & sandbox runtime constraints (memory/disk caps, allowed base images)
- Optional `FailureFeedback` (from Gate 4 or Gate 6 design defect routing)

### 4.3 Outputs Produced (`ArchitectureOutput`)
- **Artefact Files:**
  - `docs/architecture.md` (with embedded Mermaid component & data-flow diagrams)
  - `docs/architecture.json` (structured contracts & tasks)
  - `contracts/openapi.yaml` (or CLI/module interface spec if non-HTTP)
  - `docs/adrs/ADR-*.md`
- **Structured Fields:**
  - `system_boundaries` & `components`: Module tree, file paths (`src/...`), responsibilities, language (`python` | `rust`)
  - `technology_selection`: Exact dependencies (pinned to standard packages available in sandbox profiles)
  - `data_design`: Entities, SQL/struct schemas, relationships
  - `interface_contracts`: API routes (`method`, `path`, request/response schemas, status codes) or Rust/Python module trait/function signatures
  - `architecture_decisions`: List of `{adr_id: "ADR-01", req_ids: ["REQ-001"], title, decision, rationale, alternatives_considered}`
  - `work_items`: List of `{task_id: "TASK-01", title, description, target_language: "python|rust", req_ids: [...], adr_ids: [...], target_files: [...], depends_on: [...], acceptance_criteria_ids: [...]}`

### 4.4 Validation Gate 4 Criteria
1. Every `REQ-*` from `SRSOutput` is covered by at least one `ADR-*` and at least one `TASK-*` (100% forward coverage).
2. `work_items` dependency graph (`depends_on`) is a **strict DAG** (acyclic check verified via topological sort).
3. All `target_files` are relative paths strictly inside the workspace (no `..` or absolute paths).
4. Mermaid diagrams pass syntax check; OpenAPI/JSON contracts parse without error.

---

## 5. Agent 4: Implementation & Integration Agent

### 5.1 Role & Persona
Executes scoped engineering work items (`TASK-*`) one dependency wave at a time inside an **isolated Docker sandbox**, generating clean, documented, idiomatic **Python** and/or **Rust** code conforming strictly to the Architecture Document and Interface Contracts, verifying local compilation/linting/unit checks, and committing traceable code changes to Git.

### 5.2 Inputs Consumed
- Assigned `WorkItem` (`TASK-xx`)
- `ArchitectureOutput` (`docs/architecture.md`, `contracts/openapi.yaml`, `data_design`)
- Linked `REQ-*` & `AC-*` definitions from `SRSOutput`
- Current workspace repository snapshot (`HEAD` commit SHA)
- Optional `FailureFeedback` (from Gate 5 build error, Gate 6 QA defect report, or Gate 7 human rejection)

### 5.3 Outputs Produced (`ImplementationOutput`)
- **Artefact Files (in workspace repo):**
  - Source modules (`src/...` for Python or `crates/...` / `src/*.rs` for Rust)
  - Build & dependency manifests (`pyproject.toml` / `requirements.txt` and/or `Cargo.toml`)
  - Developer unit tests (`tests/unit/...`) and inline docstrings/comments
  - `docs/implementation_notes.md`
- **Structured Fields:**
  - `task_id`: Implemented task identifier (`TASK-05`)
  - `git_commit_sha`: Git commit hash produced by the Tool Gateway
  - `modified_files`: Exact list of created/updated files
  - `build_command` & `build_status`: Exit code and log summary from sandbox
  - `unit_test_status`: Self-check unit test outcome
  - `integration_compatibility_notes`: Confirmation of adherence to `openapi.yaml` / interface contracts

### 5.4 Sandbox Execution Rules & Gate 5 Criteria
- **Zero Host Execution:** All code writes stay within the isolated project workspace; all compilation (`cargo check`, `cargo build`), formatting/linting (`ruff check`, `cargo clippy -- -D warnings`), and smoke unit tests run inside ephemeral Docker containers via the Rust Sandbox Supervisor.
- **Traceable Commit Format:** Commit messages automatically include task and requirement metadata: `feat(TASK-05): implement login API [REQ-001] [ADR-01]`.
- **Validation Gate 5 Criteria:**
  1. Non-empty Git diff recorded cleanly in a single verified commit SHA.
  2. Static check & build succeed inside sandbox (`exit_code == 0` for `ruff`/`python -m py_compile` and/or `cargo check`/`cargo clippy`).
  3. All modified files match or extend `target_files` declared in `ArchitectureOutput` (preventing unauthorized architecture drift).

---

## 6. Agent 5: Quality Engineering Agent

### 6.1 Role & Persona
Acts as an **independent adversarial verifier** (never modifying production business logic directly). Derives concrete test scenarios (`TC-*`) from SRS acceptance criteria and interface contracts, executes automated unit/API/integration tests inside a clean Docker sandbox, checks code quality/security hygiene, and issues authoritative **Verification Evidence** (`PASS` or `FAIL` with defect root-cause classification).

### 6.2 Inputs Consumed
- `SRSOutput` (`REQ-*`, `NFR-*`, `AC-*`)
- `ArchitectureOutput` (API/Interface contracts & `TASK-*` mappings)
- `ImplementationOutput` (`git_commit_sha`, modified files)
- Fresh read-only snapshot of the project Git repository at `git_commit_sha`

### 6.3 Outputs Produced (`QualityReportOutput`)
- **Artefact Files:**
  - Test scripts (`tests/qa/test_*.py` and/or Rust integration tests `tests/*.rs`)
  - `reports/test_report.md` & `reports/verification_evidence.json`
  - `reports/defect_report.json` (if any failures)
- **Structured Fields:**
  - `test_cases`: List of `{tc_id: "TC-12", req_id: "REQ-001", ac_id: "AC-001", task_id: "TASK-05", title, test_type, status: "PASS|FAIL", duration_ms}`
  - `overall_status`: `"PASS"` or `"FAIL"`
  - `execution_logs_ref`: Artefact ID / file path of raw stdout/stderr
  - `coverage_summary`: Line/function coverage % (when available via `pytest-cov` / `cargo-llvm-cov`) + requirement coverage %
  - `defects`: List of `{defect_id, tc_id, severity: "CRITICAL|HIGH|MEDIUM|LOW", root_cause_stage: "IMPLEMENTATION|ARCHITECTURE|REQUIREMENTS", summary, reproduction_steps, stderr_excerpt}`

### 6.4 Validation Gate 6 Criteria
1. Every `REQ-*` and `AC-*` in the SRS has **at least one** executed `TC-*` (100% test-to-requirement mapping).
2. All `TC-*` records show `status == "PASS"` with zero skipped or mocked-out core assertions.
3. No `CRITICAL` or `HIGH` static security/lint violations remain.
4. On `FAIL`, structured `defects` with `root_cause_stage` route the workflow back to the responsible agent.

---

## 7. Agent 6: Release & DevOps Agent

### 7.1 Role & Persona
Operates **only after Gate 7 (Human Approval)** has granted a formal `Go` decision. Packages validated source code, generates reproducible deployment configurations (`Dockerfile`, `docker-compose.yml`, startup scripts), validates a clean container build and health-check smoke test inside the sandbox, and emits release documentation.

### 7.2 Inputs Consumed
- Validated Git commit SHA (`HEAD` verified by Quality Engineering)
- `QualityReportOutput` (`PASS` verification evidence)
- `HumanApprovalRecord` (signed approval ID, reviewer timestamp, notes)
- `ArchitectureOutput` (runtime dependencies, exposed ports, environment variable template)

### 7.3 Outputs Produced (`ReleaseOutput`)
- **Artefact Files:**
  - `release/Dockerfile` & `release/docker-compose.yml` (or multi-stage Rust+Python Dockerfile)
  - `release/.env.example` & `release/deploy.sh`
  - `release/RELEASE_NOTES.md`
  - `release/release_manifest.json` & `release/deployment_check_logs.txt`
  - Exportable build bundle `release/release_package_{version}.tar.gz`
- **Structured Fields:**
  - `release_version`: Semantic version (`v1.0.0`)
  - `source_commit_sha`: Exact verified Git SHA packaged
  - `verification_evidence_id`: Foreign key proving Gate 6 & Gate 7 passed
  - `image_build_status`: Result of clean `docker build` / packaging validation
  - `smoke_check_results`: Environment & health-check output
  - `checksum_sha256`: Checksum of the release tarball

### 7.4 Release Gate Invariant
The Release & DevOps Agent **enforces a hard runtime guard**: before executing, it verifies in PostgreSQL that `Gate 6 == PASSED` and `Gate 7 (Human Approval) == APPROVED` for the exact `git_commit_sha` being packaged. Any mismatch aborts execution with a `GovernanceViolationError`.

---

## 8. Document Navigation

- Proceed to [07_Orchestration_Design.md](./07_Orchestration_Design.md) for the LangGraph `StateGraph`, node graph, and checkpointing implementation.
- Proceed to [08_Data_and_Artifact_Design.md](./08_Data_and_Artifact_Design.md) for database tables and artefact schema definitions.
