# 13 — Implementation Roadmap

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-13` |
| **Version** | `1.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `Report SPI-1.pdf` (Weeks 1–10 Diary, §7–§9), `Sponfership-Letter.jpeg` |
| **Primary Owner** | All Team Members — Group No. 35 |

---

## 1. Academic Timeline Continuity (Semester 5 $\rightarrow$ Semester 6)

This Final Year project spans two consecutive semesters of the **Diploma in Computer Engineering (Academic Year 2026–2027)** at Vidyavardhini's Bhausaheb Vartak Polytechnic, under industry mentorship from **Talakunchi Networks Private Limited**:

- **Semester 5 (`SPI - 315003`, August 2026 – November 2026) — COMPLETED:**
  - Group formation, topic selection, and industry sponsorship confirmation (`Sponfership-Letter.jpeg`, 28 Sept 2026).
  - Literature survey covering MetaGPT, CrewAI, AutoGen/AG2, LangGraph, SWE-bench, SWE-agent, and NIST AI RMF (`Report SPI-1.pdf` §2, §14).
  - Problem formulation, project synopsis, SRS baseline, system architecture diagrams (`Architecture.jpeg`, `Workflow.jpeg`), hardware/software planning, resource allocation, and project diary Weeks 1–10.
  - Deep technical documentation suite (`docs/01` through `docs/14`, Nov 2026).
- **Semester 6 (Final Year Capstone Implementation, December 2026 – March 2027) — THIS ROADMAP:**
  - Full engineering implementation, Rust+Docker sandbox hardening, Next.js dashboard construction, controlled scenario evaluation, mentor sign-off, and final MSBTE capstone submission by **30 March 2027**.
  - *(Administrative Note: The sponsorship letter dated 28 Sept 2026 states `17 August 2026 – 30 March 2026`; within the 2026–2027 academic calendar, `30 March 2026` is a clerical year typo for **`30 March 2027`**.)*

---

## 2. Semester 6 Visual Roadmap (Dec 2026 – Mar 2027)

```mermaid
flowchart LR
    P1["Phase 1: Dec 1 - Dec 20, 2026\nFoundation, Postgres, Auth &\nRust Sandbox Runner"]
    P2["Phase 2: Dec 21, 2026 - Jan 15, 2027\nLangGraph StateGraph, LiteLLM &\nUpstream Agents 1-3 + Gates 1-4"]
    P3["Phase 3: Jan 16 - Feb 10, 2027\nDAG Scheduler, Agents 4-6,\nSandbox Exec & HITL Gate 7"]
    P4["Phase 4: Feb 11 - Feb 28, 2027\nNext.js Dashboard, WebSockets,\nTraceability & Approval UI"]
    P5["Phase 5: Mar 1 - Mar 18, 2027\nIntegration Testing, Benchmarks\nEVAL-A..D & Sponsor Review"]
    P6["Phase 6: Mar 19 - Mar 30, 2027\nFinal Polish, Black Book Report\n& Capstone Viva Defense"]

    P1 --> P2 --> P3 --> P4 --> P5 --> P6
```

---

## 3. Detailed Phase Breakdown & Milestones

### Phase 1: Core Infrastructure & Rust Sandbox Foundation (Dec 1 – Dec 20, 2026)
- **Deliverables:**
  - Initialize monorepo layout (`backend/`, `sandbox-runner/`, `frontend/`, `docker/`, `evals/`).
  - Configure `docker-compose.yml` with PostgreSQL 16 + Alembic initial schema migration (`users`, `projects`, `project_runs`, `artefacts`, `traceability_links`, `audit_logs`, etc.).
  - Implement FastAPI core app, health endpoints, JWT authentication (`/api/v1/auth/*`), and project CRUD APIs.
  - Build Rust `sdlc-sandboxd` daemon (`tokio` + `bollard`) with path canonicalizer, allowlist validator, cgroup limits, and timeout enforcement.
  - Build pre-warmed offline Docker images (`sdlc/sandbox-python:3.11` and `sdlc/sandbox-rust:1.80`).
- **Exit Milestone (`M1`):** FastAPI creates authenticated project + Git workspace, and Rust `sdlc-sandboxd` successfully executes an isolated Python `pytest` and Rust `cargo test` inside ephemeral `--network=none` containers.

### Phase 2: LangGraph Orchestrator, LLM Layer & Upstream Agents 1–3 (Dec 21, 2026 – Jan 15, 2027)
- **Deliverables:**
  - Implement LangChain / LiteLLM multi-provider router (Gemini, OpenAI, Claude, Ollama) with fallback and `llm_invocations` telemetry logging.
  - Configure LangGraph `StateGraph` + `AsyncPostgresSaver` checkpointing (`SDLCState`).
  - Implement Git Artefact Repository manager (versioning, SHA-256 hashing, unified diffs) + `traceability_links` ingestion.
  - Implement **Agent 1 (Business Analysis)**, **Agent 2 (Requirements Engineering)**, and **Agent 3 (Solution Architecture)** with strict Pydantic schemas.
  - Implement deterministic **Validation Gates 1–4** (schema checks, `GOAL -> REQ -> ADR -> TASK` linkage validation, acyclic DAG check).
- **Exit Milestone (`M2`):** Submitting a Product Vision produces verified, versioned BRD, SRS, Architecture Doc, OpenAPI contracts, ADRs, and acyclic `TASK-*` work items persisted in PostgreSQL + Git.

### Phase 3: Downstream Execution, Rework Loops & Release (Jan 16 – Feb 10, 2027)
- **Deliverables:**
  - Implement `schedule_next_task` topological work-item scheduler.
  - Implement **Agent 4 (Implementation & Integration)** generating Python/Rust code and committing per task via Git Tool Gateway.
  - Implement **Gate 5** (build, `ruff`/`clippy`, secret scanner, unit sanity inside Rust sandbox).
  - Implement **Agent 5 (Quality Engineering)** deriving `TC-*` suites from SRS acceptance criteria, executing tests in clean Docker containers, and emitting `VerificationEvidence` + `DefectReport`.
  - Implement **Gate 6** conditional rework loops (Code Defect $\rightarrow$ Implementation; Design Defect $\rightarrow$ Architecture; max retries escalation).
  - Implement LangGraph `interrupt()` **Gate 7 (Human Approval)** and **Agent 6 (Release & DevOps)** packaging + smoke verification.
- **Exit Milestone (`M3`):** Complete CLI/API end-to-end run from Vision through Human Approval to verified Release Package, including passing automated Gate 6 rework test.

### Phase 4: Next.js Observability Dashboard & Live Streaming (Feb 11 – Feb 28, 2027)
- **Deliverables:**
  - Scaffold Next.js + TypeScript + Tailwind CSS + shadcn/ui application with JWT login/session flow.
  - Build FastAPI WebSocket event broker (`/ws/projects/{id}`) with replay support (`since_seq`).
  - Build **Project Dashboard & Creation Wizard**, **7-Phase Pipeline Monitor**, **Artefact Explorer & Version Diff Viewer**, **Interactive Traceability Linked-Chain Matrix**, **Live Execution Log Terminal**, and **Gate 7 Human Approval Console**.
  - Write Vitest component unit tests for UI state and rendering.
- **Exit Milestone (`M4`):** Full-stack visual walkthrough demonstrating live execution streaming, artefact inspection, traceability exploration, and interactive Go/No-Go approval from browser UI.

### Phase 5: Integration Testing, Controlled Evaluation & Sponsor Review (Mar 1 – Mar 18, 2027)
- **Deliverables:**
  - Complete full pytest + cargo test + Vitest automated test suite and sandbox security containment suite.
  - Execute controlled benchmark evaluations **EVAL-A** (Customer Feedback), **EVAL-B** (Auth & Product Catalog CRUD), **EVAL-C** (Rust + Python Memory-Safe Analyzer), and **EVAL-D** (Defect Rework Injection).
  - Run A/B baseline comparison (Manual Disconnected AI Chat vs. Platform) and compute LCR, TCov, TCR, CER, resource RSS, and cost metrics.
  - Conduct formal industry review demonstration with **Talakunchi Networks Private Limited** mentor.
- **Exit Milestone (`M5`):** Signed benchmark results table, zero critical defects, and industry sponsor feedback incorporated.

### Phase 6: Final Polish, Academic Report & Defense (Mar 19 – Mar 30, 2027)
- **Deliverables:**
  - Freeze codebase (`v1.0.0` release tag), verify clean `docker compose up` reproducibility on fresh machine.
  - Compile Final Year Project Report ("Black Book") incorporating architecture diagrams, code walkthroughs, test outputs, and empirical KPI analysis.
  - Prepare live demonstration script (plus recorded fallback video) and defend Capstone Viva before MSBTE/Polytechnic evaluators.
- **Exit Milestone (`M6`):** Final Year Capstone Project successfully submitted and defended by **30 March 2027**.

---

## 4. Team Ownership Matrix (Group No. 35)

Aligned with Weeks 7 & 8 of `Report SPI-1.pdf`:

| Student (Roll No.) | Primary Ownership Areas | Key Deliverables |
|---|---|---|
| **Furange Ajinkya Nitesh** (`2413`) | Orchestration, FastAPI Backend & Rust Sandbox | LangGraph `StateGraph`, checkpointer, FastAPI REST/WS server, JWT auth, Rust `sdlc-sandboxd`, Python/Rust Docker images |
| **Pawar Avika Vinod** (`2450`) | Agent Workflows & Next.js Dashboard | Prompt engineering & schemas for Agents 1–6, Next.js + TypeScript + Tailwind/shadcn UI views, WebSocket log terminal, Vitest |
| **Durge Samruddhi Rajesh** (`2467`) | System Architecture, Validation Gates & Docs | Gate 1–7 validator rules, DAG scheduler, OpenAPI/traceability contracts, `docs/` maintenance, Final Black Book report coordination |
| **Gupta Vaiza Babulal** (`2528`) | Shared Context, DB/Git Repo & Evaluation | PostgreSQL/Alembic models, Git Artefact Repository, Traceability coverage engine, `pytest` / security suites, EVAL-A..D benchmarking |

---

## 5. Project Risk Register & Mitigations

Expanded from Week 8 of `Report SPI-1.pdf`:

| Risk ID | Risk Description | Likelihood | Impact | Mitigation Strategy |
|---|---|---|---|---|
| **RSK-01** | **LLM API Rate Limits, Latency, or Quota Exhaustion** | High | High | Multi-provider LiteLLM router with automatic fallback to local **Ollama** (`qwen2.5-coder` / `llama3.1`) plus cached replay cassettes for automated tests. |
| **RSK-02** | **Inconsistent / Malformed Agent Outputs** | Medium | High | Strict Pydantic v2 structured output enforcement, low temperatures (`0.1–0.3`), automated Validation Gates 2–6, and targeted self-repair retries. |
| **RSK-03** | **Infinite Rework Loops / Token Burn** | Medium | High | Hard circuit breaker (`max_retries = 3`) escalating cleanly to `HUMAN_ESCALATION` with token-usage counters visible on dashboard. |
| **RSK-04** | **RAM / Storage Bottlenecks on 8–16 GB Host** | Medium | Medium | Lightweight Rust sandbox supervisor (`< 30 MB` RSS), slim Alpine/Bookworm images, ephemeral container auto-destruction, and strict `512 MB–1 GB` container caps. |
| **RSK-05** | **Unsafe Generated Code Execution** | Low | Critical | Fail-closed Rust Tool Gateway, `--network=none`, `--cap-drop=ALL`, non-root UID, and secret scanner before commits. |
| **RSK-06** | **Integration Drift Between Team Modules** | Medium | Medium | Frozen API & JSON schemas in `docs/08` and `docs/09`, weekly integration merges, and shared `docker-compose.yml` testing. |

---

## 6. Document Navigation

- Proceed to [14_Decision_Records.md](./14_Decision_Records.md) for the formal Architecture Decision Records (`ADR-001` through `ADR-008`) explaining every technology choice.
