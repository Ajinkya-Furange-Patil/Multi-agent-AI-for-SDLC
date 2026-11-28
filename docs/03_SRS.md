# 03 — Software Requirements Specification (SRS)

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-03` |
| **Version** | `1.0.0` |
| **Standard Reference** | IEEE Std 830 / ISO/IEC/IEEE 29148 Adapted Specification |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `Report SPI-1.pdf` (Week 5 SRS, §6–§8), `Architecture.jpeg`, `Workflow.jpeg` |
| **Primary Owner** | Durge Samruddhi Rajesh (Roll No. 2467) & Gupta Vaiza Babulal (Roll No. 2528) |

---

## 1. Introduction

### 1.1 Purpose
This Software Requirements Specification (SRS) defines the complete functional, non-functional, interface, and system constraints for the **Multi-Agent AI Software Development Life Cycle** prototype platform. It serves as the contractual engineering baseline for implementation across the Backend API, LangGraph Orchestrator, Six Specialist Agents, Rust+Docker Execution Sandbox, PostgreSQL + Git Artefact Repository, and Next.js Observability Dashboard.

### 1.2 Intended Audience
- **Development Team (Group No. 35):** Backend, Agent/Orchestration, Frontend, and QA/Data engineers implementing Semester 6 milestones.
- **Academic Evaluators & Guides:** Faculty at Vidyavardhini's Bhausaheb Vartak Polytechnic reviewing system completeness and verification coverage.
- **Industry Mentor:** Talakunchi Networks Private Limited technical reviewers validating industry alignment and safety guarantees.

### 1.3 Definitions & Acronyms

| Term / Acronym | Definition |
|---|---|
| **SDLC** | Software Development Life Cycle |
| **BRD** | Business Requirements Document (produced by Product & Business Analysis Agent) |
| **SRS** | Software Requirements Specification (system baseline or agent-produced project SRS) |
| **ADR** | Architecture Decision Record (`ADR-xx`) |
| **HITL** | Human-in-the-Loop approval checkpoint |
| **Artefact** | A versioned, typed deliverable (document, schema, code commit, test report, or release bundle) produced or consumed by an agent |
| **Traceability Link** | Directed relationship connecting `REQ -> ADR -> TASK -> Commit -> TC -> Evidence` |
| **Validation Gate** | Automated and/or human checkpoint verifying exit criteria before advancing to the next SDLC stage |
| **Sandbox** | Isolated ephemeral Docker container supervised by the Rust Execution Runner |

---

## 2. Overall Description

### 2.1 System Context & User Personas

| Persona | Role | Primary Interactions |
|---|---|---|
| **Project Owner / Operator** | Initiates projects and oversees delivery | Submits product vision, configures LLM provider/model, monitors live dashboard, reviews artefacts, executes Go/No-Go decisions at Human Approval Gate (or retries). |
| **Evaluator / Reviewer** | Assesses prototype quality & compliance | Inspects requirements-to-verification traceability matrix, downloads audit logs, compares evaluation KPIs across benchmark runs. |
| **System Administrator** | Configures environment & credentials | Manages JWT users, `.env` LLM API keys / Ollama endpoints, Docker base images, and PostgreSQL backups. |

### 2.2 Product Perspective
The platform operates as a self-contained, containerized local/team web system composed of five interacting runtime subsystems:
1. **Next.js Observability Dashboard** (`React + TypeScript + Tailwind CSS + shadcn/ui`)
2. **FastAPI Backend Service** (`Python 3.10+`, REST + WebSockets + JWT Auth)
3. **LangGraph Orchestration & Governance Engine** (managing the 6 specialist agents + LiteLLM/LangChain provider layer)
4. **Rust Sandbox Supervisor & Docker Execution Infrastructure** (isolating Python & Rust builds/tests and Git/linter tools)
5. **Shared Artefact & Metadata Store** (`PostgreSQL` + `Local Filesystem` + `Git Repository`)

---

## 3. Functional Requirements (`FR`)

Functional requirements are grouped by subsystem and mapped directly to the seven core functional areas defined in Week 5 of `Report SPI-1.pdf` (User Goal Submission, Task Decomposition, Agent Assignment, Agent Communication, Shared Project Context, Workflow Monitoring, Validation).

### 3.1 Authentication & Project Management (`FR-01` to `FR-05`)

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| **FR-01** | **User Authentication (JWT)** | Must Have | Users register/login via `/api/v1/auth/login` receiving signed JWT access & refresh tokens; all protected REST and WebSocket endpoints reject missing or expired tokens with `401 Unauthorized`. |
| **FR-02** | **Product Vision Submission** | Must Have | Authenticated users submit a new project containing `title`, `vision_statement`, `target_stack` (`python`, `rust`, or `python+rust`), `llm_profile`, and optional constraints; system initializes a Project Brief and Git workspace. |
| **FR-03** | **Project Lifecycle Controls** | Must Have | Users can `start`, `pause`, `resume`, `cancel`, or `retry` a project workflow from the dashboard or API, with transitions recorded in the audit log. |
| **FR-04** | **LLM Profile Configuration** | Must Have | Users can select per-project or per-agent LLM providers (Gemini, OpenAI, Claude, or local Ollama) and model IDs via encrypted/env-backed configuration without hardcoding keys in code or artefacts. |
| **FR-05** | **Project Listing & Deletion** | Should Have | Dashboard lists active, paused, completed, and failed projects with search/filter by status and clean workspace archival/deletion. |

### 3.2 Orchestration, Task Decomposition & Agent Assignment (`FR-06` to `FR-12`)

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| **FR-06** | **Seven-Phase Lifecycle Execution** | Must Have | LangGraph orchestrator advances each project sequentially through: (1) Project Initiation, (2) Business Analysis, (3) Requirements Engineering, (4) Solution Architecture, (5) Implementation & Integration, (6) Quality Engineering, and (7) Release Preparation (with Human Approval Gate prior to Release). |
| **FR-07** | **Work Item Task Decomposition** | Must Have | Following Solution Architecture, the orchestrator parses architecture specifications into discrete, dependency-ordered engineering work items (`TASK-01`, `TASK-02`, ...), each linked to parent `REQ-*` and `ADR-*` IDs. |
| **FR-08** | **Role-Based Agent Dispatch** | Must Have | Orchestrator dispatches tasks exclusively to the designated specialist agent based on current stage and validates agent output against strict Pydantic schemas. |
| **FR-09** | **Structured Inter-Agent Hand-Offs** | Must Have | Agents never exchange unstructured chat histories as their primary contract; hand-offs occur solely via typed artefact references stored in the Shared Artefact Repository. |
| **FR-10** | **Deterministic Checkpointing** | Must Have | Every node entry and exit in LangGraph persists a state checkpoint in PostgreSQL so workflows survive server restarts and resume cleanly from the last completed gate. |
| **FR-11** | **Dependency Blocking & Scheduling** | Must Have | Implementation work items with `depends_on` relationships remain in `BLOCKED` state until all prerequisite work items reach `VERIFIED`. |
| **FR-12** | **Retry Bounds & Escalation** | Must Have | Failed validation or test steps increment a `retry_count`; if `retry_count <= max_retries` (default 3), the task loops back with structured failure evidence; otherwise, workflow transitions to `PAUSED_FOR_HUMAN` with an escalation alert. |

### 3.3 Specialist Agent Capabilities (`FR-13` to `FR-18`)

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| **FR-13** | **Product & Business Analysis Agent** | Must Have | Consumes Project Brief / Vision; generates versioned BRD containing problem statement, stakeholder matrix, business goals (`GOAL-*`), scope boundaries, assumptions, and measurable success metrics. |
| **FR-14** | **Requirements Engineering Agent** | Must Have | Consumes BRD; generates structured SRS containing functional requirements (`REQ-xxx`), non-functional requirements (`NFR-xxx`), user stories, use cases, and testable acceptance criteria (`AC-xxx`). |
| **FR-15** | **Solution Architecture Agent** | Must Have | Consumes SRS; produces System Architecture Document, Mermaid component/data-flow diagrams, technology selection, data models, OpenAPI/interface contracts, `ADR-xx` records, and linked `TASK-xx` breakdowns. |
| **FR-16** | **Implementation & Integration Agent** | Must Have | Consumes Architecture Doc, Interface Contracts, and assigned `TASK-xx`; writes modular **Python** and/or **Rust** source code, unit tests, build scripts (`pyproject.toml`/`Cargo.toml`), and configuration files inside the Docker sandbox, committing changes to Git. |
| **FR-17** | **Quality Engineering Agent** | Must Have | Consumes SRS Acceptance Criteria, Interface Contracts, and Implementation commits; generates test scenarios (`TC-xx`) and automated tests, runs test/lint suites in the Docker sandbox, and emits `VerificationEvidence` (`PASS`/`FAIL`, logs, coverage/defect report). |
| **FR-18** | **Release & DevOps Agent** | Must Have | Triggered only after Human Approval (`Gate 7`); packages validated source code, generates/verifies production `Dockerfile` & `docker-compose.yml` or release archive, runs final container build smoke checks, and emits `Release Notes` and `Deployment Logs`. |

### 3.4 Shared Artefact Repository & Traceability (`FR-19` to `FR-23`)

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| **FR-19** | **Versioned Artefact Storage** | Must Have | Every generated document, schema, code snapshot, test report, and release bundle is persisted with `artefact_id`, `type`, `version` (monotonic integer), `sha256_checksum`, `file_path`, `git_commit_sha`, and `created_by_agent`. |
| **FR-20** | **Immutable Revision History** | Must Have | Re-running a stage after feedback creates `version + 1` rather than overwriting previous versions, enabling side-by-side diff inspection. |
| **FR-21** | **Bidirectional Traceability Matrix** | Must Have | System stores explicit edges in `traceability_links` connecting `REQ -> ADR -> TASK -> Commit -> TC -> Evidence`, supporting both 1:1 and 1:N relationships. |
| **FR-22** | **Orphan & Coverage Detection** | Must Have | Platform automatically computes **Traceability Coverage %** (percentage of `REQ-*` items linked through to passing `VerificationEvidence`) and flags unimplemented or untested requirements. |
| **FR-23** | **Artefact Download & Export** | Should Have | Users can preview rendered Markdown/JSON/code diffs in the UI and export the complete project bundle (docs + code + traceability CSV/JSON) as a ZIP archive. |

### 3.5 Validation Gates & Human-in-the-Loop Governance (`FR-24` to `FR-27`)

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| **FR-24** | **Automated Stage Validation Gates** | Must Have | Between every lifecycle stage, a deterministic Validation Gate checks schema validity, mandatory fields, reference integrity (e.g., every `TASK` references an existing `REQ`/`ADR`), and build/test pass status. |
| **FR-25** | **Failure Evidence Routing** | Must Have | On gate failure, a `GateEvaluation` record containing structured failure diagnostics is stored and routed back to the responsible upstream agent stage. |
| **FR-26** | **Mandatory Human Approval Gate** | Must Have | Before Release & DevOps execution, workflow pauses in `AWAITING_HUMAN_APPROVAL`; the user must explicitly submit `APPROVE` (proceed to Release) or `REJECT` with review comments (route back to target stage). |
| **FR-27** | **Audit Event Trail** | Must Have | Every state transition, gate decision, LLM call summary, sandbox execution, and human approval writes an append-only record to `audit_logs`. |

### 3.6 Isolated Execution & Observability (`FR-28` to `FR-32`)

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| **FR-28** | **Ephemeral Docker Sandbox Execution** | Must Have | Builds, linters (`ruff`, `clippy`), compilers (`cargo build`), and tests (`pytest`, `cargo test`) execute strictly inside ephemeral Docker containers created per task/check and destroyed immediately after capturing logs/artefacts. |
| **FR-29** | **Rust Sandbox Supervisor & Tool Gateway** | Must Have | A dedicated Rust runner enforces memory limits, CPU quotas, wall-clock timeouts, allowed command allowlists, and streams bounded stdout/stderr back to the backend. |
| **FR-30** | **Live WebSocket Dashboard Streaming** | Must Have | Connected dashboard clients receive real-time events (< 500 ms dispatch latency from backend event) for stage transitions, agent progress, log lines, gate outcomes, and token usage. |
| **FR-31** | **Interactive Traceability & Lineage Graph** | Must Have | Dashboard renders an interactive linked-chain view allowing users to click any `REQ-xxx` and inspect its downstream `ADR`, `TASK`, `Commit`, `TC`, and `PASS`/`FAIL` status. |
| **FR-32** | **Evaluation Metrics Summary** | Should Have | Dashboard and CLI evaluation runner calculate and display Lifecycle Completion, Traceability Coverage, Task-Completion Rate, Retry Count, Token Cost, and Wall-Clock Duration per run. |

---

## 4. Non-Functional Requirements (`NFR`)

| ID | Category | Requirement Specification | Verification Metric / Target |
|---|---|---|---|
| **NFR-01** | **Security & Isolation** | Agent-generated code must run as a non-root user inside Docker with network disabled (during untrusted code execution), dropped Linux capabilities (`--cap-drop=ALL`), read-only rootfs where feasible, and strict path-traversal prevention. Secrets/API keys must never be mounted inside task containers or committed to generated Git repos. | Zero host filesystem writes outside workspace; 100% pass on sandbox escape/security unit tests. |
| **NFR-02** | **Memory & Resource Efficiency** | Platform infrastructure (API, Postgres, Dashboard, Rust Runner) plus an active sandbox container must operate within hardware budgets (`8 GB RAM` min / `16 GB RAM` rec). Rust sandbox supervisor memory footprint `< 30 MB` RSS; sandbox container defaults capped (e.g., `512 MB–1 GB` RAM, `1.0` CPU, `120s` execution timeout). | Peak RSS verified via `docker stats` and system monitor during benchmark runs. |
| **NFR-03** | **Reliability & Fault Containment** | An agent failure, malformed LLM JSON output, or sandbox crash (`OOMKilled` / `SIGKILL` timeout) must not crash the FastAPI server or corrupt PostgreSQL state. LangGraph checkpoints allow deterministic recovery. | 100% graceful handling of simulated container timeout and malformed LLM response tests. |
| **NFR-04** | **Observability & Responsiveness** | REST metadata queries return in `< 300 ms` (p95) locally; WebSocket log streaming reflects sandbox stdout lines within `< 500 ms`; all structured backend logs include `project_id`, `run_id`, `stage`, and `task_id`. | Automated API latency benchmark + UI responsiveness checks. |
| **NFR-05** | **Extensibility & Modularity** | Agents, validation gates, LLM providers, and target runtime profiles (`python`, `rust`) must follow clean interface contracts (`BaseAgent`, `LLMClient`, `SandboxProfile`) so new agents or languages can be added without modifying core orchestrator state logic. | Adding a mock agent or provider requires changes confined to registry/config modules. |
| **NFR-06** | **Maintainability & Type Safety** | Python code uses full type hints + Pydantic v2; Rust modules compile warning-free under `cargo clippy`; Next.js frontend passes strict TypeScript (`tsc --noEmit`). | CI/local lint checks pass with zero type or clippy errors. |
| **NFR-07** | **Traceability & Auditability** | Every deliverable artefact and validation outcome must be cryptographically/commit-linked and retained across project runs for complete academic/audit reproducibility. | 100% of stage outputs have matching DB records, SHA-256 hashes, and audit entries. |
| **NFR-08** | **Usability** | The Next.js dashboard must clearly visualize the 7-phase SDLC pipeline, highlight active/blocked/failed stages, and allow non-expert reviewers to inspect artefacts and approve/reject gates within 3 clicks. | Positive walkthrough verification during internal and mentor reviews. |

---

## 5. External Interface Requirements

### 5.1 User Interface (Next.js Observability Dashboard)
- **Auth View:** Login / Session verification screen backed by JWT.
- **Project Overview & Creation Wizard:** Vision input form, target runtime selector (`Python`, `Rust`, `Python + Rust`), LLM provider selector.
- **Pipeline & State Machine Visualizer:** Live status of the 7 phases, Validation Gates 1–7, retry counters, and active agent indicator.
- **Artefact Explorer & Version Diff Viewer:** Tree browser for BRD, SRS, Architecture, ADRs, Source Code, Test Reports, Release Package with Markdown preview and syntax-highlighted code viewer.
- **Traceability Matrix / Linked-Chain Explorer:** Filterable table and node graph showing `REQ -> ADR -> TASK -> Commit -> TC -> Evidence`.
- **Approval & Governance Console:** Gate detail panel displaying checklist results, failure diagnostics, and **Approve / Request Rework** action modal with required review rationale.
- **Execution Logs & Metrics Stream:** Real-time WebSocket terminal log viewer (container stdout/stderr + orchestrator events + token/latency metrics).

### 5.2 Hardware Interfaces & Specifications
Aligned with `Report SPI-1.pdf` Section 7:

| Component | Minimum Requirement | Recommended Requirement |
|---|---|---|
| **Processor** | Quad-core, 2.0 GHz | Quad-core, 2.5 GHz+ |
| **Memory (RAM)** | 8 GB | 16 GB+ |
| **Storage** | 5 GB free disk space | 15 GB+ SSD |
| **Network** | Stable broadband (for hosted LLM APIs / image pulls) | Low-latency stable connection |

### 5.3 Software Interfaces
- **Operating System:** Windows 10/11 (64-bit with WSL2 Docker backend) or Linux (64-bit, kernel cgroups v2).
- **Backend Runtime:** Python 3.10+, FastAPI, Uvicorn, SQLAlchemy 2.x, Alembic, LangGraph, LangChain/LiteLLM.
- **Systems / Sandbox Runtime:** Rust (`rustc` / `cargo` stable 1.78+), Docker Engine 24+ / Docker Compose v2.
- **Database:** PostgreSQL 15/16.
- **Frontend Runtime:** Node.js 20 LTS, Next.js (App Router, React 18/19), TypeScript, Tailwind CSS, shadcn/ui, Vite/Vitest.
- **Version Control:** Git 2.40+ (for both team development and per-project artefact repository commits).

---

## 6. Requirements Traceability Baseline (Meta-Mapping)

| SRS Group | Implemented By Component | Verified In |
|---|---|---|
| `FR-01` – `FR-05` | FastAPI Auth & Project Service ([09_API_Specification.md](./09_API_Specification.md)) | Integration API Tests ([11_Testing_and_Evaluation.md](./11_Testing_and_Evaluation.md)) |
| `FR-06` – `FR-12` | LangGraph Orchestrator ([07_Orchestration_Design.md](./07_Orchestration_Design.md)) | State-Machine & Checkpoint Tests |
| `FR-13` – `FR-18` | Six Specialist Agents ([06_Agent_Specifications.md](./06_Agent_Specifications.md)) | Agent Schema & Controlled Scenario Evals |
| `FR-19` – `FR-23` | PostgreSQL + Git Artefact Repo ([08_Data_and_Artifact_Design.md](./08_Data_and_Artifact_Design.md)) | Traceability Coverage & Integrity Tests |
| `FR-24` – `FR-27` | Validation Gate Engine & Audit Logger ([05_System_Workflow.md](./05_System_Workflow.md)) | Gate Rejection / Rework Loop Tests |
| `FR-28` – `FR-29` | Rust Sandbox Supervisor & Docker ([10_Execution_and_Security.md](./10_Execution_and_Security.md)) | Security Containment & Resource Limit Tests |
| `FR-30` – `FR-32` | Next.js Dashboard & WebSocket Hub ([04_System_Architecture.md](./04_System_Architecture.md)) | UI Component & WebSocket Streaming Tests |
