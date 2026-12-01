# Multi-Agent AI Software Development Life Cycle

> **A Coordinated, Orchestrator-Led Prototype for Automated Software Delivery**  
> **Project Group No.:** 35 | **Program:** Diploma in Computer Engineering (TYCO) | **Academic Year:** 2026–2027  
> **Institution:** Vidyavardhini's Bhausaheb Vartak Polytechnic, Vasai Road (W), Palghar – 401202  
> **Industry Sponsor:** Talakunchi Networks Private Limited, Mumbai

---

## Executive Summary

Modern software engineering spans interconnected stages—product vision, business analysis, requirements engineering, solution architecture, implementation, quality verification, and release preparation. When engineers rely on disconnected AI coding assistants, context fragments across chats, artefacts lose versioned continuity, and developers are forced to perform repetitive manual context transfers and ad-hoc validation.

**Multi-Agent AI Software Development Life Cycle** is an artefact-driven, orchestrator-led multi-agent software engineering platform. Instead of treating AI assistants as isolated conversational tools, the system connects **six role-specialised AI agents** beneath a central **LangGraph Orchestration & Governance Layer**, backed by a **Shared Artefact Repository (PostgreSQL + Local Filesystem + Git)**, a **Rust + Python + Docker isolated execution infrastructure**, a **FastAPI REST/WebSocket backend**, and a **Next.js (React + TypeScript) Observability Dashboard**.

---

## Core System Capabilities

- **End-to-End Lifecycle Automation (7 Phases):** Converts a raw product vision into structured Business Requirements (BRD), Software Requirements Specifications (SRS), Solution Architecture & Work Items, Implementation Code, Verification Evidence, and Release Packages.
- **Six Role-Specialised AI Agents:** Product & Business Analysis, Requirements Engineering, Solution Architecture, Implementation & Integration, Quality Engineering, and Release & DevOps.
- **Stateful LangGraph Orchestration & Validation Gates:** Enforces explicit workflow state transitions, dependency resolution, automated validation gates, human-in-the-loop (HITL) sign-off, and failure-evidence feedback loops back to responsible stages.
- **End-to-End Traceability Chain:** Maintains bi-directional linked chains from Business Requirement (`REQ-xxx`) $\rightarrow$ Architecture Decision (`ADR-xx`) $\rightarrow$ Engineering Work Item (`TASK-xx`) $\rightarrow$ Git Commit (`commit SHA`) $\rightarrow$ Test Case (`TC-xx`) $\rightarrow$ Verification Evidence (`PASS`/`FAIL`).
- **Rust + Python + Docker Execution Sandbox:** Ephemeral, resource-bounded Docker containers supervised by a lightweight Rust sandbox runner and tool gateway for safe compilation, linting, and testing of Python and Rust target workloads.
- **Configurable Multi-Provider LLM Backend:** Unified LangChain/LiteLLM abstraction supporting hosted APIs (Google Gemini, OpenAI, Anthropic Claude) and local LLMs (Ollama) with token/cost telemetry.
- **Real-Time Observability Dashboard:** Next.js (React + TypeScript + Tailwind CSS + shadcn/ui) interface with JWT authentication and live WebSocket streams for workflow progress, artefact inspection, lineage graphs, execution logs, and gate approvals.

---

## Technology Stack

| Layer | Technologies | Purpose |
|---|---|---|
| **Presentation / Dashboard** | Next.js (React), TypeScript, Tailwind CSS, shadcn/ui, Vitest (Vite tooling) | Observability dashboard, artefact explorer, lineage visualization, HITL approval UI |
| **API & Service Layer** | Python 3.10+, FastAPI, Pydantic v2, WebSockets, JWT (`PyJWT` / `python-jose`) | REST APIs, real-time WebSocket event streams, authentication, task & artefact endpoints |
| **Orchestration Engine** | LangGraph (with PostgreSQL checkpointer) | Stateful DAG/cyclic workflow orchestration, stage gates, retries, HITL interrupts |
| **LLM Abstraction** | LangChain / LiteLLM (Gemini, OpenAI, Claude, Ollama) | Multi-provider routing, structured outputs, fallback, token/cost accounting |
| **Execution & Tooling** | Rust (Sandbox Supervisor / Tool Gateway), Docker Engine, Python/Cargo toolchains | Isolated ephemeral containers, cgroup resource bounds, Git/linter/test execution |
| **Persistence & Artefacts** | PostgreSQL, SQLAlchemy (Async), Alembic, Local Filesystem + Git | Workflow metadata, traceability graph, versioned documents, source code, logs |
| **Testing & Quality** | `pytest`, `cargo test`, `ruff`, `clippy`, Vitest, Controlled Evaluation Scenarios | Automated unit/integration testing and benchmark lifecycle evaluation |

---

## Documentation Index (`docs/`)

All engineering, architectural, operational, and governance specifications for the Final Year project reside in [`docs/`](./docs/):

| Document | Title | Scope & Contents |
|---|---|---|
| [01_Project_Overview.md](./docs/01_Project_Overview.md) | **Project Overview** | Background, project identity, academic & sponsorship context, objectives, high-level system overview, literature synthesis, and expected outcomes |
| [02_Problem_Statement_and_Scope.md](./docs/02_Problem_Statement_and_Scope.md) | **Problem Statement & Scope** | Pain points of fragmented AI tooling, literature gap analysis, strict prototype boundaries, in-scope vs. out-of-scope matrix, assumptions, and constraints |
| [03_SRS.md](./docs/03_SRS.md) | **Software Requirements Specification** | IEEE 830-aligned functional requirements (`FR-*`), non-functional requirements (`NFR-*`), user personas, external interfaces, and hardware/software specs |
| [04_System_Architecture.md](./docs/04_System_Architecture.md) | **System Architecture** | Six-layer technical architecture, Rust + Python + Docker execution design, LLM backend abstraction, component responsibilities, and deployment topology |
| [05_System_Workflow.md](./docs/05_System_Workflow.md) | **System Workflow** | Seven-phase lifecycle pipeline, state machine with Validation Gates 1–7 & HITL approval, swimlane artefact flow, sequence diagrams, and rework loops |
| [06_Agent_Specifications.md](./docs/06_Agent_Specifications.md) | **Agent Specifications** | Detailed contracts for all six specialist agents: personas, input/output schemas, prompt engineering rules, allowed tools, validation criteria, and failure modes |
| [07_Orchestration_Design.md](./docs/07_Orchestration_Design.md) | **Orchestration Design** | LangGraph `StateGraph` topology, typed shared state, node/edge routing, conditional gates, Postgres checkpointing, HITL interrupts, and exception recovery |
| [08_Data_and_Artifact_Design.md](./docs/08_Data_and_Artifact_Design.md) | **Data & Artefact Design** | PostgreSQL relational schema (ERD, tables, indexes, Alembic migrations), versioned artefact repository layout, Git integration, and traceability data model |
| [09_API_Specification.md](./docs/09_API_Specification.md) | **API Specification** | FastAPI REST endpoints (`/api/v1/*`), JWT auth contracts, Pydantic request/response schemas, WebSocket event protocol (`/ws/projects/{id}`), and error taxonomy |
| [10_Execution_and_Security.md](./docs/10_Execution_and_Security.md) | **Execution & Security** | Rust + Docker sandbox architecture, container lifecycle, cgroup/network/seccomp isolation, tool gateway controls, secrets handling, and prompt-injection defenses |
| [11_Testing_and_Evaluation.md](./docs/11_Testing_and_Evaluation.md) | **Testing & Evaluation** | Multi-layer test pyramid (Python, Rust, Next.js), integration/E2E suites, controlled benchmark scenarios (Feedback, Auth+Catalog, Rust+Python), and quantitative KPIs |
| [12_Development_Guidelines.md](./docs/12_Development_Guidelines.md) | **Development Guidelines** | Monorepo layout, Python/Rust/TypeScript coding standards, Git branching & commit conventions, PR checklist, environment setup, and team workflow |
| [13_Implementation_Roadmap.md](./docs/13_Implementation_Roadmap.md) | **Implementation Roadmap** | Continuity from Semester 5 (SPI-315003) into the accelerated December 2026 implementation sprint (final deadline 30 December 2026), team ownership, milestones, and risk register |
| [14_Decision_Records.md](./docs/14_Decision_Records.md) | **Architecture Decision Records** | Formal ADRs documenting rationale, alternatives, and trade-offs for LangGraph, Rust+Python+Docker, PostgreSQL+Git, Next.js+Tailwind, LiteLLM, and JWT |
| [15_Learning_Plan.md](./docs/15_Learning_Plan.md) | **Team Learning & Upskilling Plan** | Individual & shared learning roadmap for all 4 team members, syllabus, PoCs, and 2-week ramp-up schedule |
| [16_Implementation_and_Validation_Plan.md](./docs/16_Implementation_and_Validation_Plan.md) | **Implementation & Validation Plan** | Phase-by-phase build blueprint (Phases 0–5), module layouts, validation checklists, dependency map, and team ownership matrix |

---

## Reference Materials (`Semester 5 documents/`)

The foundational Semester 5 project artefacts used as the verified baseline for this documentation suite are preserved in [`Semester 5 documents/`](./Semester%205%20documents/):
- `Report SPI-1.pdf` — Semester 5 SPI-315003 Project & Diary Report (Weeks 1–10, Literature Review, System Design, Hardware/Software Specs, Diagrams, Bibliography)
- `Multi-Agent_AI_Software_Development_Team_Synopsis(1).docx` — Approved Project Synopsis & Customer-Feedback Case Study
- `Architecture.jpeg` — High-Level Technical Architecture & 7-Phase Workflow Diagram
- `Workflow.jpeg` — Six-Layer System Workflow & Observability Architecture Diagram
- `Sponfership-Letter.jpeg` — Industry Sponsorship & Mentorship Confirmation from Talakunchi Networks Private Limited

---

## Project Team (Group No. 35)

| Roll No. | Enrollment No. | Student Name | Class | Primary Focus Area |
|---|---|---|---|---|
| 2413 | 24111000342 | **Furange Ajinkya Nitesh** | TYCO1 | Orchestration Layer (LangGraph), Backend APIs (FastAPI), Task Coordination |
| 2450 | 24111000381 | **Pawar Avika Vinod** | TYCO1 | Specialised Agent Workflows & Observability Dashboard (Next.js / TypeScript) |
| 2467 | 24111000398 | **Durge Samruddhi Rajesh** | TYCO1 | System Architecture, Requirements Engineering, Documentation & Coordination |
| 2528 | 24111000423 | **Gupta Vaiza Babulal** | TYCO2 | Shared Context, Artefact Repository, Quality Engineering & Validation |

**Industry Mentor & Sponsor:** Vishal Shah, Chief Executive Officer, Talakunchi Networks Private Limited.
