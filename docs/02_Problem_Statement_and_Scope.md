# 02 — Problem Statement and Scope

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-02` |
| **Version** | `1.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `Report SPI-1.pdf` (§2.7, §3, §10, §11), Synopsis (§4, §6, §8) |
| **Primary Owner** | Durge Samruddhi Rajesh (Roll No. 2467) & Furange Ajinkya Nitesh (Roll No. 2413) |

---

## 1. Problem Statement

Software engineering requires tightly synchronized collaboration across sequential and iterative lifecycle stages: **product vision**, **business analysis**, **requirements engineering**, **solution architecture**, **implementation and integration**, **quality verification**, and **release preparation**. Every downstream stage relies on accurate, validated outputs from upstream stages.

Today, individual developers and small engineering teams frequently adopt standalone AI assistants (conversational chat interfaces, single-file code generators, or isolated testing helpers) to accelerate discrete tasks. However, **using disconnected AI tools across a multi-stage software lifecycle introduces severe structural bottlenecks**:

1. **Context Fragmentation & Manual Re-prompting:** Upstream intent (business goals, stakeholder constraints, architectural invariants) does not automatically flow to coding or testing agents. Engineers must repeatedly summarize, copy, and paste context between prompts—increasing human coordination effort and introducing transcription drift.
2. **Inconsistent & Unvalidated Artefacts:** Free-form conversational outputs lack standardized schemas, version control, and automated entry/exit criteria. Contradictions between an SRS document, an OpenAPI interface contract, and generated source code often go undetected until late manual review.
3. **Absence of End-to-End Traceability:** Isolated AI interactions do not preserve structured lineage connecting business requirements (`REQ-xxx`), architecture decisions (`ADR-xx`), implementation tasks (`TASK-xx`), source commits, and test evidence (`TC-xx`). Auditing why a code module exists or whether every acceptance criterion was actually tested becomes guesswork.
4. **Lack of Lifecycle Governance & Controlled Rework:** When an implementation fails verification tests, standalone assistants force the developer to manually diagnose the root cause, reconstruct context, and re-prompt the appropriate stage. There is no automated gate that blocks unvalidated code from advancing toward release or routes structured failure evidence back to the responsible stage.
5. **Unsafe & Non-Isolated Tool Execution:** Running AI-generated builds, package installations, and test suites directly on a local workstation risks environment pollution, memory/CPU exhaustion, unintended filesystem mutations, and security hazards.
6. **Limited Operational Visibility:** Without a unified observability dashboard, stakeholders cannot inspect real-time workflow state, see which agent owns a blocked task, review artefact versions, or exercise structured human-in-the-loop (HITL) approval before release.

### Formal Problem Definition
> *How can role-specialised AI agents be orchestrated within an **artefact-driven, stateful software development lifecycle platform**—combining central LangGraph governance, a shared versioned artefact repository, bidirectional requirements-to-verification traceability, automated validation gates with structured rework loops, Rust-supervised Docker execution sandboxes, and real-time observability—to reduce manual coordination effort while preserving artefact consistency and verifiable software delivery within a controlled prototype scope?*

---

## 2. Literature Gap Synthesis

From the Semester 5 comparative evaluation of **MetaGPT**, **CrewAI**, **AutoGen / AG2**, and **LangGraph** (`Report SPI-1.pdf` Section 2.5–2.7), seven specific capability gaps motivate this system:

| Gap ID | Identified Gap | How This Prototype Addresses the Gap |
|---|---|---|
| **GAP-01** | **Shared Project Context** | Central PostgreSQL metadata store + shared versioned artefact repository readable by every stage without manual copy-paste. |
| **GAP-02** | **Persistent & Versioned Artefacts** | Every BRD, SRS, Architecture Doc, ADR, API Contract, Code Commit, and Test Report is stored with immutable revision history and Git hashes. |
| **GAP-03** | **End-to-End Traceability** | Explicit relational links (`REQ -> ADR -> TASK -> Commit -> TC -> Evidence`) persisted in PostgreSQL and visualized on the dashboard. |
| **GAP-04** | **Lifecycle Validation Gates** | Automated Pydantic/schema checks, build/test exit-code gates, and a mandatory Human Approval gate before Release. |
| **GAP-05** | **Isolated Execution Sandboxes** | Ephemeral Docker containers supervised by a Rust resource-bounded runner/tool gateway executing Python & Rust builds/tests cleanly. |
| **GAP-06** | **Workflow Visibility & Governance** | Real-time Next.js dashboard streaming WebSocket execution logs, state-machine progress, gate status, and audit events. |
| **GAP-07** | **Central Lifecycle Orchestration** | LangGraph `StateGraph` explicitly models SDLC stages, task dependency DAGs, conditional feedback loops, and checkpoint recovery. |

---

## 3. Project Scope & System Boundaries

Because this is a **Final Year Diploma Capstone Prototype** executed by a 4-member student team targeting final project delivery by **30 December 2026** on standard development hardware (8–16 GB RAM), **strict scoping is essential** to achieve depth, reliability, and verifiable results rather than shallow breadth.

### 3.1 In-Scope Capabilities (Delivered in Final Prototype)

| Domain | In-Scope Deliverables |
|---|---|
| **Lifecycle Workflow** | 7-phase SDLC pipeline (`Initiation -> Business Analysis -> Requirements -> Architecture -> Implementation -> Testing & Verification -> Release Preparation`) with explicit Validation Gates 1–7 and Human Approval Gate. |
| **Multi-Agent Team** | All **6 role-specialised agents**: Product & Business Analysis, Requirements Engineering, Solution Architecture, Implementation & Integration, Quality Engineering, and Release & DevOps. |
| **Orchestration Engine** | LangGraph state machine with PostgreSQL persistence/checkpointing, task dependency tracking, max-retry guardrails, and structured failure-evidence rework loops. |
| **Target Code Generation Stacks** | Controlled software projects in **Python (FastAPI / CLI)** and **Rust (`cargo` services / CLI utilities)**—leveraging Rust + Python for memory-safe, deterministic execution and system management. |
| **Artefact & Data Layer** | PostgreSQL database (via SQLAlchemy + Alembic) for workflow/traceability metadata + Local Filesystem & Git repository for versioned markdown specs, JSON contracts, source code, and test reports. |
| **LLM Backend** | Multi-provider configurable adapter (LangChain / LiteLLM) supporting **Google Gemini**, **OpenAI**, **Anthropic Claude**, and local **Ollama** models with per-agent model assignment and token usage logging. |
| **Execution & Security** | Rust-based sandbox supervisor & tool gateway managing ephemeral **Docker containers** with CPU/RAM/timeout bounds, disabled/restricted network during untrusted runs, non-root execution, and sanitized workspace mounts. |
| **Backend & Auth** | Python 3.10+ FastAPI service layer exposing REST endpoints (`/api/v1/*`), WebSocket real-time streams (`/ws/*`), and **JWT-based authentication**. |
| **Dashboard UI** | Next.js (React + TypeScript) + Tailwind CSS + shadcn/ui observability portal featuring Project Creation, Pipeline Stage Monitor, Artefact Explorer & Diff Viewer, Traceability Matrix, Live Execution Logs, and Gate Approval Interface. |
| **Evaluation** | Controlled evaluation across defined benchmark scenarios measuring **Lifecycle Completion**, **Traceability Coverage**, **Task-Completion Rate**, and **Coordination Effort**. |

### 3.2 Out-of-Scope Boundaries (Explicitly Excluded from Prototype)

| Excluded Area | Rationale for Exclusion | Future Extension Path |
|---|---|---|
| **Unrestricted Enterprise Multi-Repo Monoliths** | Existing multi-million-LOC legacy codebases exceed context limits and sandbox hardware budgets (8–16 GB RAM). | Incremental repository indexing / RAG ingestion (Post-Prototype). |
| **Live Cloud / Kubernetes Production Deployment** | The Release & DevOps agent prepares validated release packages, Dockerfiles, compose configs, and CI manifests locally—without pushing live changes to AWS/GCP/Azure production clusters. | Automated CD promotion pipelines with cloud IAM integrations. |
| **External SaaS Integrations (Jira, Linear, Slack, GitHub Apps)** | External webhooks and enterprise SaaS connectors add auth/webhook complexity without improving core orchestration research validity; local Git & internal task DB provide self-contained traceability. | Adapter plugins for GitHub Issues, Jira, and Slack notifications. |
| **Multi-Tenant Enterprise RBAC & Billing** | Prototype implements single-tenant / team-level JWT authentication and project isolation rather than multi-organization SSO/SAML, billing quotas, or full RBAC matrices. | Enterprise RBAC, policy engines (OPA), and SSO integration. |
| **Arbitrary Multi-Language Polyglot Toolchains** | Supporting Java, C++, Go, .NET, and mobile SDKs simultaneously bloats Docker image sizes past the 5–15 GB storage budget. Target sandboxes are constrained to **Python** and **Rust** (plus optional static frontend/API assets). | Pluggable language runtime container profiles. |
| **Autonomous Production Release Without Human Sign-Off** | Unsupervised release violates safety and governance principles; Human Approval before final Release is mandatory by design. | Policy-driven risk scoring for low-risk auto-promotion. |

---

## 4. Assumptions & Operational Constraints

### 4.1 Explicit Engineering Assumptions
1. **Host Environment:** The platform runs on a 64-bit Windows 10/11 (with WSL2) or Linux host with Docker Engine/Desktop active, Python 3.10+, Rust (`rustc`/`cargo`) toolchain, and Node.js 20+ installed.
2. **LLM Availability:** At least one configured LLM provider credential (Gemini/OpenAI/Claude API key) or a running local Ollama instance with a tool-capable model is supplied by the operator.
3. **Controlled Scenario Complexity:** Evaluated user visions target modular backend services, REST APIs, CLI tools, or small full-stack services (typically 3–15 requirements and 3–20 tasks per project run) suitable for deterministic verification within finite LLM token budgets and hardware limits.
4. **Human Operator Participation:** A human project owner reviews outputs at the **Human Approval Gate** (and optionally at configurable intermediate stage gates or when max automated retries are exceeded).

### 4.2 Hard System Constraints
- **Hardware Ceiling (`Report SPI-1.pdf` §7):** Must operate reliably on minimum hardware (`Quad-core 2.0 GHz, 8 GB RAM, 5 GB free disk`) and run smoothly on recommended hardware (`Quad-core 2.5 GHz+, 16 GB+ RAM, 15 GB+ SSD`). This directly motivates using lightweight Rust sandbox workers and pruned Alpine/Slim Python & Rust Docker images.
- **Deterministic Retry Limits:** Cyclic rework loops (e.g., Quality $\rightarrow$ Implementation) are capped (default `max_retries = 3` per work item/stage) to prevent infinite LLM token burn and deadlocks, escalating to `HUMAN_REVIEW_REQUIRED` upon exhaustion.
- **Safety Isolation:** No LLM-generated application code or shell test command may execute directly on the host OS outside the Docker sandbox boundary.

---

## 5. Reconciliation of Semester 5 Baseline Evolution

To ensure complete transparency between Semester 5 documentation (`Report SPI-1.pdf`) and Semester 6 implementation specifications:

1. **Agent Naming Evolution:** Early diary entries (Weeks 1, 4, 5) brainstormed technical-layer names (*Frontend, Backend, Database, Testing, DevOps, Security/Red Team*). By Week 6, Section 5 of `Report SPI-1.pdf`, `Architecture.jpeg`, and `Workflow.jpeg`, the team formally consolidated these into the **six SDLC-role agents** documented in [06_Agent_Specifications.md](./06_Agent_Specifications.md), with security and static checks integrated into the Quality Engineering Agent and Rust Execution Sandbox layer.
2. **Orchestration Selection:** Semester 5 documents left **LangGraph or AutoGen/AG2** open for evaluation. As reflected in `Architecture.jpeg`, `Workflow.jpeg`, and Semester 6 architecture sign-off, **LangGraph** is selected as the primary orchestration engine (documented in **ADR-001** in [14_Decision_Records.md](./14_Decision_Records.md)).
3. **Database Selection:** While Sem 5 text mentioned a "lightweight database", `Architecture.jpeg` and `Workflow.jpeg` explicitly specify **PostgreSQL**, realized via Docker Compose + SQLAlchemy + Alembic (**ADR-003**).
4. **Execution & Sandbox Stack:** **Rust + Python + Docker** was adopted for memory-safe sandbox supervision, bounded resource management, and polyglot Python/Rust target execution (**ADR-002**).
5. **Frontend Stack:** **Next.js (React + TypeScript) + Tailwind CSS + shadcn/ui** with WebSockets and JWT authentication realizes the React Observability Dashboard specified in `Architecture.jpeg` and `Workflow.jpeg` (**ADR-004**).

---

## 6. Document Navigation

- Proceed to [03_SRS.md](./03_SRS.md) for the complete Software Requirements Specification (`FR-*` and `NFR-*`).
- Review [14_Decision_Records.md](./14_Decision_Records.md) for formal justifications of all technology choices.
