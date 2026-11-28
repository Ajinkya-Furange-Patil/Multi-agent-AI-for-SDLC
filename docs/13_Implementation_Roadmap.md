# 13 — Implementation Roadmap

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-13` |
| **Version** | `2.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `Report SPI-1.pdf` (Weeks 1–10 Diary, §7–§9), `Sponfership-Letter.jpeg` |
| **Hard Delivery Deadline** | **30 December 2026** (Accelerated 4-Week High-Velocity Sprint) |
| **Primary Owner** | All Team Members — Group No. 35 |

---

## 1. Academic Timeline & Hard Deadline (30 December 2026)

This Final Year Capstone Project is scheduled for completion and formal submission on **30 December 2026**:

- **Semester 5 Initiation & Foundation (August 2026 – November 2026) — COMPLETED:**
  - Topic selection, industry mentorship confirmation from **Talakunchi Networks Private Limited** (`Sponfership-Letter.jpeg`, 28 Sept 2026).
  - Literature survey (MetaGPT, CrewAI, AutoGen/AG2, LangGraph, SWE-bench, NIST AI RMF).
  - Problem formulation, synopsis approval, SRS baseline, system architecture, hardware/software planning, and comprehensive engineering documentation (`docs/01`–`docs/15`).
- **High-Velocity Capstone Implementation Sprint (December 1 – December 30, 2026) — THIS ROADMAP:**
  - To meet the **30 December 2026** final project deadline, all development, integration, controlled evaluation, and final documentation are executed across **four intensive 7-day sprints**, ending with full system freeze and capstone defense readiness on **30 December 2026**.

---

## 2. 4-Week Sprint Schedule to 30 December 2026

```mermaid
flowchart LR
    S1["Sprint 1: Dec 1 - Dec 7\nCore Infrastructure, DB,\nAuth & Rust Sandbox Runner"]
    S2["Sprint 2: Dec 8 - Dec 15\nLangGraph StateGraph, LiteLLM,\nAgents 1-3 & Gates 1-4"]
    S3["Sprint 3: Dec 16 - Dec 22\nAgents 4-6, Sandbox Exec,\nNext.js UI & WebSockets"]
    S4["Sprint 4: Dec 23 - Dec 28\nFull E2E Integration, Benchmarks\nEVAL-A..D & Sponsor Review"]
    SF["Final Delivery: Dec 29 - Dec 30\nCode Freeze, Final Black Book\n& Capstone Viva Submission"]

    S1 --> S2 --> S3 --> S4 --> SF
```

---

## 3. Sprint Breakdown, Ownership & Deliverables

### Sprint 1: Core Substrates, PostgreSQL & Rust Sandbox (Dec 1 – Dec 7, 2026)
- **Primary Focus:** Establish monorepo plumbing, relational schemas, JWT authentication, and isolated Docker container execution.
- **Deliverables:**
  - Initialize monorepo directory layout (`backend/`, `sandbox-runner/`, `frontend/`, `docker/`, `evals/`).
  - Deploy `docker-compose.yml` with PostgreSQL 16 + Alembic initial migration for all 14 tables (`projects`, `artefacts`, `traceability_links`, `audit_logs`, etc.).
  - Implement FastAPI `/api/v1/auth/*` (JWT access/refresh tokens + password hashing) and project CRUD endpoints.
  - Implement compiled Rust `sdlc-sandboxd` daemon (`tokio` + `bollard`) with path canonicalizer, command allowlist, memory/CPU cgroup bounds, and timeout killers.
  - Build pre-warmed offline sandbox images (`sdlc/sandbox-python:3.11` and `sdlc/sandbox-rust:1.80`).
- **Exit Milestone (`M1` — Target: Dec 7, 2026):**
  - Authenticated user creates a project workspace via FastAPI.
  - Rust `sdlc-sandboxd` executes isolated `pytest` and `cargo test` runs inside ephemeral `--network=none` containers with verified timeout and memory caps.

---

### Sprint 2: LangGraph Orchestrator, LLM Backend & Upstream Planning (Dec 8 – Dec 15, 2026)
- **Primary Focus:** Build the state machine engine, multi-provider LLM abstraction, and Agents 1–3 producing verified specs.
- **Deliverables:**
  - Implement LangChain / LiteLLM router (Google Gemini, OpenAI, Claude, local Ollama) with fallback and `llm_invocations` token/cost tracking.
  - Build LangGraph `StateGraph` with PostgreSQL durable checkpointing (`AsyncPostgresSaver`) and typed `SDLCState`.
  - Implement Git Artefact Repository manager (versioning `v1, v2`, SHA-256 hashing, Git commits) + `traceability_links` ingestion.
  - Implement **Agent 1 (Product & Business Analysis)** producing structured `BRDOutput`.
  - Implement **Agent 2 (Requirements Engineering)** generating `SRSOutput` (`REQ-*`, `NFR-*`, `AC-*`).
  - Implement **Agent 3 (Solution Architecture)** generating architecture specs, ADRs, interface contracts (`openapi.yaml`), and `TASK-*` DAG.
  - Enforce **Gates 1–4** (Pydantic schema checks, referential integrity, and topological DAG acyclic verification).
- **Exit Milestone (`M2` — Target: Dec 15, 2026):**
  - User submits Product Vision; LangGraph advances through Phases 1–4 producing verified, versioned BRD, SRS, Architecture, and an acyclic `TASK-*` dependency graph saved in PostgreSQL + Git.

---

### Sprint 3: Downstream Execution, Next.js UI & Real-Time Streaming (Dec 16 – Dec 22, 2026)
- **Primary Focus:** Implement code generation, quality testing, human approval, and the Next.js dashboard.
- **Deliverables:**
  - Implement `schedule_next_task` topological task scheduler.
  - Implement **Agent 4 (Implementation & Integration)** generating Python/Rust source code and committing via Git Tool Gateway.
  - Implement **Gate 5** (sandbox compile, `ruff`/`clippy`, regex secret scanner, unit smoke check).
  - Implement **Agent 5 (Quality Engineering)** generating automated tests from acceptance criteria and emitting `VerificationEvidence` (`PASS`/`FAIL`) + `DefectReport`.
  - Implement **Gate 6** rework routing (Code Defect $\rightarrow$ Implementation; Design Defect $\rightarrow$ Architecture) with max-retry limits.
  - Implement LangGraph `interrupt()` at **Gate 7 (Human Approval Gate)** and **Agent 6 (Release & DevOps)** packaging.
  - Scaffold Next.js + TypeScript + Tailwind CSS + `shadcn/ui` frontend.
  - Implement FastAPI WebSocket broker (`/ws/projects/{id}`) streaming live container stdout/stderr and stage updates to the dashboard.
  - Build Pipeline Stepper, Artefact Viewer, and Human Approval Modal.
- **Exit Milestone (`M3` — Target: Dec 22, 2026):**
  - End-to-end execution from vision through code generation and QA verification, pausing at Gate 7 for human sign-off on the Next.js dashboard, then building verified release package.

---

### Sprint 4: Full E2E Benchmarking, Traceability & Sponsor Review (Dec 23 – Dec 28, 2026)
- **Primary Focus:** Rigorous validation, controlled scenario benchmarks, and industry mentor presentation.
- **Deliverables:**
  - Build the **Traceability Matrix & Linked-Chain Graph** view on the dashboard (`REQ -> ADR -> TASK -> Commit -> TC -> Evidence`).
  - Run full automated test suites (`pytest`, `cargo test`, `Vitest`).
  - Execute controlled benchmark evaluations:
    - **EVAL-A:** Customer Feedback Capability (Synopsis §14 Case Study).
    - **EVAL-B:** Auth & Product Catalog CRUD API (`Report SPI-1.pdf` p. 12).
    - **EVAL-C:** Rust + Python Memory-Safe Log Analyzer.
    - **EVAL-D:** Deliberate Defect Injection & Automated Rework Loop.
  - Calculate empirical metrics: **Lifecycle Completion Rate (`LCR`)**, **Traceability Coverage (`TCov`)**, **Task-Completion Rate (`TCR`)**, and **Coordination Effort Reduction (`CER`)**.
  - Present working prototype demonstration to **Talakunchi Networks Private Limited** mentor for formal sign-off.
- **Exit Milestone (`M4` — Target: Dec 28, 2026):**
  - All benchmark scenarios pass with $\ge 85\%$ completion rate and 100% traceability coverage; sponsor review complete.

---

### Final Delivery Sprint: Freeze, Black Book & Viva Prep (Dec 29 – Dec 30, 2026)
- **Primary Focus:** Code freeze, academic report compilation, and final project submission.
- **Deliverables:**
  - Code freeze and Git release tag `v1.0.0-final`.
  - Verify clean, zero-configuration local launch via `docker compose up`.
  - Finalize MSBTE Final Year Project Report ("Black Book"), binding all architecture diagrams, screenshots, benchmark graphs, and the Talakunchi Networks sponsorship letter.
  - Prepare capstone presentation slides and live demonstration script.
- **Exit Milestone (`M5` — Hard Deadline: Dec 30, 2026):**
  - **Complete project, code, documentation, and evaluation officially submitted on 30 December 2026.**

---

## 4. Team Ownership & Daily Responsibilities (Dec 1 – Dec 30)

| Member | Primary Modules | Daily Ownership & Accountability |
|---|---|---|
| **Furange Ajinkya Nitesh** (`2413`) | LangGraph Orchestrator, FastAPI Backend & Rust Runner | Days 1–7: FastAPI auth & Rust sandbox runner.<br>Days 8–15: LangGraph state machine & checkpoints.<br>Days 16–22: WebSocket server & Gate 7 HITL.<br>Days 23–30: E2E runner & final deployment packaging. |
| **Pawar Avika Vinod** (`2450`) | Specialist Agents & Next.js Observability Dashboard | Days 1–7: Next.js + Tailwind scaffold & LiteLLM test.<br>Days 8–15: Agents 1–3 prompt templates & Pydantic output.<br>Days 16–22: Agents 4–6, WebSocket terminal & approval UI.<br>Days 23–30: Traceability graph UI & demo walkthrough. |
| **Durge Samruddhi Rajesh** (`2467`) | Validation Gates, DAG Scheduling & Project Documentation | Days 1–7: Monorepo standards & initial gate models.<br>Days 8–15: Gates 1–4 validators & DAG topological scheduler.<br>Days 16–22: Gate 5 & 6 validators, clippy/ruff & secret scanner.<br>Days 23–30: Black Book report compilation & viva slides. |
| **Gupta Vaiza Babulal** (`2528`) | PostgreSQL DB, Git Artefact Repo & Evaluation Benchmarks | Days 1–7: Docker PostgreSQL, SQLAlchemy models & Alembic.<br>Days 8–15: Git versioning repository manager & SHA-256 hashes.<br>Days 16–22: Traceability SQL engine & `pytest` integration suite.<br>Days 23–30: Benchmark suites EVAL-A..D & empirical KPI calculation. |

---

## 5. Daily Standup & Risk Containment Policy

Because the timeline is compressed to **30 days**:
1. **Daily 15-Minute Standup:** Every morning at 09:30 AM, each member answers:
   - What did I complete yesterday?
   - What will I complete today?
   - Any blockers?
2. **Immediate Blocker Escalation:** Any technical blocker unresolved for $> 4\text{ hours}$ must be escalated to the Buddy Pair partner or team leads.
3. **Daily Git PR Integration:** Work is merged into `main` daily through small, reviewed pull requests to avoid end-of-project integration disasters.

---

## 6. Document Navigation

- Proceed to [15_Learning_Plan.md](./15_Learning_Plan.md) for the accelerated, parallelized upskilling schedule.
- Proceed to [14_Decision_Records.md](./14_Decision_Records.md) for the architecture decisions underpinning this schedule.
