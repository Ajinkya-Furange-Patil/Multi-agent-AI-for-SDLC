# 01 — Project Overview

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-01` |
| **Version** | `1.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Subtitle** | A Coordinated, Orchestrator-Led Prototype for Automated Software Delivery |
| **Course / Program** | Diploma in Computer Engineering (TYCO) — Final Year Project (Academic Year 2026–2027) |
| **Institution** | Vidyavardhini's Bhausaheb Vartak Polytechnic, Vasai Road (W), Palghar – 401202, Maharashtra |
| **Group Number** | Project Group No. 35 |
| **Industry Sponsor** | Talakunchi Networks Private Limited, Mumbai |
| **Primary Owner** | Durge Samruddhi Rajesh (Roll No. 2467) & All Team Members |

---

## 1. Introduction & Background

Software delivery is a tightly coupled, lifecycle-driven engineering discipline. Starting from an initial product vision or business need, teams progress through stakeholder and market analysis, formal requirements specification, solution architecture, iterative code implementation, automated quality verification, and release packaging. Every stage consumes structured outputs generated upstream and produces verified artefacts required downstream.

With the rapid adoption of Large Language Models (LLMs) in software engineering, practitioners increasingly use AI assistants for isolated tasks such as generating boilerplate functions, summarizing requirements, drafting unit tests, or writing deployment scripts. However, operating these AI tools independently creates a critical coordination bottleneck:

1. **Fragmented Context:** Context established during product planning or architecture design is trapped inside separate chat windows or ad-hoc prompts.
2. **Manual Context Transfer:** Human developers act as manual message brokers—copying requirements, API schemas, and error traces back and forth between unrelated AI assistants.
3. **Broken Traceability:** There is no continuous, machine-verifiable link connecting a business requirement to an architecture decision, an engineering task, a Git commit, and passing test evidence.
4. **Unverified Hand-offs:** Without formal stage gates, incomplete or inconsistent AI outputs propagate silently into downstream implementation, compounding errors and rework.
5. **Unsafe Code Execution:** Generated code and build commands executed directly on a developer's host machine risk dependency conflicts, resource exhaustion, and accidental system modification.

The **Multi-Agent AI Software Development Life Cycle** project addresses these challenges by designing and evaluating a **controlled, artefact-driven prototype platform** in which **six role-specialised AI agents** collaborate through a **central LangGraph orchestration and governance layer**, persisted in a **Shared Artefact Repository (PostgreSQL + Local Filesystem + Git)**, executed inside **Rust-supervised Docker isolation sandboxes**, and monitored via a **Next.js (React + TypeScript) Observability Dashboard**.

---

## 2. Project Identity, Academic Context & Sponsorship

### 2.1 Academic Affiliation
This project serves as the Final Year Capstone Project for Group No. 35 in the Department of Computer Engineering at **Vidyavardhini's Bhausaheb Vartak Polytechnic**, affiliated with the **Maharashtra State Board of Technical Education (MSBTE)**:
- **Semester 5 (`SPI - 315003`: Seminar and Project Initiation Course):** Literature survey, gap analysis, problem formulation, SRS baseline, system architecture, resource/risk allocation, milestone planning, and project diary documentation (documented in [`Semester 5 documents/Report SPI-1.pdf`](../Semester%205%20documents/Report%20SPI-1.pdf) and [`Multi-Agent_AI_Software_Development_Team_Synopsis(1).docx`](../Semester%205%20documents/Multi-Agent_AI_Software_Development_Team_Synopsis%281%29.docx)).
- **Semester 6 (Final Year Capstone Execution, Dec 1 – Dec 30, 2026):** Accelerated prototype implementation, integration, controlled evaluation, benchmarking, and final project defense by **30 December 2026**.

*(Note on naming evolution: The Semester 5 synopsis used "Multi-Agent AI Software Development Team" as a working title while noting final confirmation before submission; the Semester 5 SPI-1 Report and Sponsorship Letter standardized on **"Multi-Agent AI Software Development Life Cycle"**.)*

### 2.2 Team Structure & Division of Ownership

| Sr. | Student Name | Roll No. | Enrollment No. | Class | Primary Technical Ownership |
|---|---|---|---|---|---|
| 1 | **Furange Ajinkya Nitesh** | 2413 | 24111000342 | TYCO1 | Central Orchestration Layer (LangGraph), FastAPI Backend Services, Task Decomposition & Coordination, Rust/Docker Execution Integration |
| 2 | **Pawar Avika Vinod** | 2450 | 24111000381 | TYCO1 | Specialised-Agent Workflows, LLM Prompt Contracts, and Next.js Observability Dashboard UI |
| 3 | **Durge Samruddhi Rajesh** | 2467 | 24111000398 | TYCO1 | System Architecture, SRS & Technical Documentation, Workflow Modelling, and Team Coordination |
| 4 | **Gupta Vaiza Babulal** | 2528 | 24111000423 | TYCO2 | Shared Context, PostgreSQL & Git Artefact Repository, Traceability Engine, and Quality/Validation Testing |

### 2.3 Industry Sponsorship
The project is formally sponsored and mentored by **Talakunchi Networks Private Limited** (10th Floor, Suvidha Square, Swami Vivekananda Road, Amboli, Andheri West, Mumbai – 400058; `www.talakunchi.com`), under the authorization of **Vishal Shah (Chief Executive Officer)** (letter dated 28th September 2026).
- **Mentorship Scope:** Technical mentorship, architecture reviews, industry SDLC alignment, and evaluation guidance.
- **Duration Note:** The sponsorship letter records the project window as `17 August 2026 – 30 March 2026`. Given the accelerated academic milestone and the team's confirmed deadline of **30 December 2026**, all prototype deliverables, benchmarking, and defense materials are completed by **30 December 2026**, matching [13_Implementation_Roadmap.md](./13_Implementation_Roadmap.md).

---

## 3. Project Objectives

Derived directly from Section 4 of `Report SPI-1.pdf` and Section 7 of the Project Synopsis, the platform is governed by nine core engineering objectives:

| Objective ID | Objective Title | Concrete Engineering Target |
|---|---|---|
| **OBJ-01** | **SDLC Lifecycle Modelling** | Model an explicit, state-driven software lifecycle spanning Project Initiation / Vision through Business Analysis, Requirements, Architecture, Implementation, Verification, Human Approval, and Release. |
| **OBJ-02** | **Role-Specialised Multi-Agent Team** | Implement six distinct, contract-bound AI agents (Product & Business Analysis, Requirements Engineering, Solution Architecture, Implementation & Integration, Quality Engineering, Release & DevOps) rather than monolithic chat prompts. |
| **OBJ-03** | **Centralised LangGraph Orchestration** | Build a deterministic orchestration and governance layer in LangGraph that decomposes objectives into dependent work items, manages workflow state transitions, and coordinates agent execution. |
| **OBJ-04** | **Artefact-Centric Shared Context** | Establish a persistent, versioned Shared Artefact Repository (PostgreSQL metadata + Local Filesystem + Git repository) storing BRDs, SRS baselines, ADRs, interface contracts, source code, and test evidence. |
| **OBJ-05** | **End-to-End Traceability** | Maintain machine-queryable bidirectional links across `REQ -> ADR -> TASK -> Commit -> TC -> Verification Evidence`, enabling lineage inspection and defect root-cause routing. |
| **OBJ-06** | **Validation Gates & Feedback Loops** | Enforce automated schema/quality validation gates and human-in-the-loop (HITL) approval checkpoints between stages so unvalidated outputs never advance downstream and failed outputs loop back with diagnostic evidence. |
| **OBJ-07** | **Isolated Rust + Docker Execution** | Execute all generated code compilation, dependency installation, static analysis, and automated testing inside ephemeral, resource-bounded Docker containers supervised by a lightweight Rust sandbox runner and tool gateway. |
| **OBJ-08** | **Real-Time Observability & Governance** | Deliver a Next.js (React + TypeScript) dashboard with JWT authentication and WebSocket streaming displaying live workflow state, agent progress, artefact diffs, traceability graphs, validation results, and audit logs. |
| **OBJ-09** | **Empirical Prototype Evaluation** | Evaluate the system across controlled project scenarios using measurable KPIs: **Lifecycle Completion Rate**, **Traceability Coverage**, **Task-Completion Rate**, and **Coordination Effort**. |

---

## 4. High-Level Solution Architecture

```mermaid
flowchart TB
    User["User / Project Owner"] -->|HTTPS & WebSocket| Dashboard["Next.js Observability Dashboard\n(React + TypeScript + Tailwind + shadcn/ui)"]
    Dashboard -->|REST JSON + WS + JWT| API["FastAPI Service Layer\n(Python 3.10+ | Auth, Projects, Artefacts, Monitoring)"]
    API -->|Task Triggers & State Queries| Orch["Orchestration & Governance Layer\n(LangGraph StateGraph + Validation Gates + HITL)"]

    subgraph Agents["Six Role-Specialised AI Agents"]
        direction LR
        A1["1. Product & Business\nAnalysis Agent"]
        A2["2. Requirements\nEngineering Agent"]
        A3["3. Solution\nArchitecture Agent"]
        A4["4. Implementation &\nIntegration Agent"]
        A5["5. Quality\nEngineering Agent"]
        A6["6. Release &\nDevOps Agent"]
    end

    Orch <--> Agents
    Agents <--> LLM["Configurable LLM Backend\n(LangChain / LiteLLM: Gemini, OpenAI, Claude, Ollama)"]
    Agents <--> Exec["Execution Infrastructure\n(Rust Sandbox Supervisor + Docker Containers + Tool Gateway)"]
    Agents <--> Data["Data & Shared Context\n(PostgreSQL + Local Filesystem + Git Artefact Repo)"]
    Orch <--> Data
    API <--> Data
```

### 4.1 Key Differentiators Over Existing Multi-Agent Frameworks

Based on the literature survey conducted in Semester 5 (`Report SPI-1.pdf` Section 2 & Bibliography):

| Framework / Reference | Core Contribution | Gap Addressed by This Project |
|---|---|---|
| **MetaGPT** (`arXiv:2308.00352`) | Role-oriented multi-agent production (PM, Architect, Engineer) exchanging structured SOP artefacts. | Fixed process pipeline; lacks configurable cyclic LangGraph gates, PostgreSQL-backed artefact lineage, and human approval checkpoints. |
| **CrewAI** | Sequential and hierarchical role-based agent collaboration. | Minimal native support for persistent versioned artefacts, Git commit binding, and strict `REQ-to-Test` traceability graphs. |
| **AutoGen / AG2** (`arXiv:2308.08155`) | Flexible multi-agent conversation patterns and code-executing proxies. | Conversational coordination without built-in SDLC state machines, stage gates, or lifecycle-wide governance. |
| **LangGraph** | Stateful graph orchestration, durable checkpointing, and HITL interrupts. | General-purpose orchestration substrate; this project specializes LangGraph specifically for SDLC stage gates, typed artefacts, and traceability. |
| **SWE-bench / SWE-agent** (`arXiv:2310.06770`, `arXiv:2405.15793`) | Issue-level coding benchmarks and Agent-Computer Interfaces (ACI). | Focuses narrowly on single-issue repository patching rather than greenfield vision-to-release SDLC coordination. |
| **NIST AI RMF** | Governance, risk management, traceability, and human oversight principles. | Operationalized in this prototype via validation gates, audit logging, and isolated sandbox containment. |

---

## 5. Expected Outcomes & Deliverables

Upon completion of the Final Year prototype on 30 December 2026, the project delivers:

1. **Working Multi-Agent SDLC Platform:** Full-stack application coordinating all six specialised agents across seven lifecycle phases from a single product vision prompt.
2. **Structured, Versioned Artefact Pipeline:** Automatic generation and Git-backed versioning of Project Briefs, BRDs, SRS documents, System Architecture specs, ADRs, Interface Contracts, Work Items, Source Code, Test Cases, Verification Reports, and Release Packages.
3. **Queryable Traceability Graph:** End-to-end linkage enabling impact inspection from any business requirement down to exact code commits and test logs.
4. **Hardened Sandbox Execution:** Ephemeral Docker container execution managed by a Rust process/resource supervisor supporting both **Python** and **Rust** generated workloads without host contamination.
5. **Interactive Governance & Observability UI:** Next.js dashboard providing real-time streaming execution logs, gate pass/fail indicators, artefact viewers, and HITL Go/No-Go approval workflows.
6. **Quantitative Evaluation Report:** Experimental measurements across controlled scenarios (Customer Feedback Service, Auth & Product Catalog API, Rust+Python Memory-Safe Microservice) comparing automated lifecycle execution against baseline manual/disconnected AI coordination.

---

## 6. Document Navigation

- Continue to [02_Problem_Statement_and_Scope.md](./02_Problem_Statement_and_Scope.md) for the formal problem definition, prototype boundaries, and scope exclusions.
- See [03_SRS.md](./03_SRS.md) for detailed functional and non-functional requirements.
- See [04_System_Architecture.md](./04_System_Architecture.md) and [05_System_Workflow.md](./05_System_Workflow.md) for full technical design and end-to-end execution flows.
