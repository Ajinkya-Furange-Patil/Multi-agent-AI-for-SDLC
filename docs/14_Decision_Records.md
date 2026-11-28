# 14 — Architecture Decision Records (ADRs)

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-14` |
| **Version** | `1.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `Report SPI-1.pdf` (§2, §6), `Architecture.jpeg`, `Workflow.jpeg` |
| **Primary Owner** | Durge Samruddhi Rajesh (Roll No. 2467) & Furange Ajinkya Nitesh (Roll No. 2413) |

---

## Purpose

This document records every foundational architectural and technology selection made for the **Multi-Agent AI Software Development Life Cycle** prototype—specifically resolving open evaluations from Semester 5 (`LangGraph` vs. `AutoGen/AG2`, persistence stack, Rust + Python execution split, frontend stack, and LLM provider strategy). Each ADR documents context, decision, alternatives evaluated, and engineering trade-offs.

---

## ADR Index

| ADR ID | Decision Title | Status |
|---|---|---|
| **ADR-001** | Standardize on LangGraph for Lifecycle Orchestration | Accepted |
| **ADR-002** | Hybrid Rust + Python + Docker Execution Architecture | Accepted |
| **ADR-003** | PostgreSQL (SQLAlchemy + Alembic) + Local Filesystem/Git Artefact Repository | Accepted |
| **ADR-004** | Next.js (React + TypeScript) with Tailwind CSS, shadcn/ui, and Vitest | Accepted |
| **ADR-005** | LangChain / LiteLLM Multi-Provider Backend with Ollama Fallback | Accepted |
| **ADR-006** | WebSockets for Real-Time Dashboard Streaming & Replay | Accepted |
| **ADR-007** | JWT Authentication with Project-Level Access Control | Accepted |
| **ADR-008** | Six SDLC-Role Agents Exchanging Typed Artefacts Over Conversational Mesh | Accepted |

---

## ADR-001: Standardize on LangGraph for Lifecycle Orchestration
- **Status:** Accepted
- **Context:** Semester 5 materials (`Report SPI-1.pdf` §6.3) evaluated both **LangGraph** and **AutoGen / AG2** as candidate orchestration substrates.
- **Decision:** Standardize on **LangGraph** (`StateGraph` + `AsyncPostgresSaver` checkpointer + `interrupt()` HITL primitives) as the sole workflow orchestration engine.
- **Alternatives Considered:**
  - *AutoGen / AG2:* Excels at free-form multi-agent chat turns and conversational code execution, but lacks built-in graph-level state machines, explicit cyclic gate routing, and Postgres-backed pause/resume semantics out of the box.
  - *CrewAI:* Simple sequential/hierarchical task abstraction, but weak support for arbitrary cyclic rework edges (Gate 6 $\rightarrow$ Architecture/Implementation) and custom checkpoint inspection.
  - *Custom Python state loop:* High boilerplate for durable checkpointing and HITL state serialization.
- **Trade-offs & Consequences:**
  - (+) Native deterministic routing between Validation Gates 1–7 and rework loops.
  - (+) Out-of-the-box durable checkpointing in PostgreSQL and clean pause/resume at Gate 7 Human Approval.
  - (-) Team must maintain strict typed state schemas (`SDLCState`) and avoid stuffing oversized file blobs into checkpoints.

---

## ADR-002: Hybrid Rust + Python + Docker Execution Architecture
- **Status:** Accepted
- **Context:** While Python dominates the AI/LLM orchestration ecosystem (LangGraph, FastAPI, LangChain), managing untrusted Docker container lifecycles, cgroup resource bounds, concurrent log streams, and target runtime evaluation requires deterministic memory management and low system overhead on 8–16 GB RAM machines.
- **Decision:** Adopt a **Rust + Python + Docker** architecture:
  1. **Python 3.10+** powers the FastAPI API, LangGraph orchestrator, and six LLM agents.
  2. **Rust (`sdlc-sandboxd`)** powers the Sandbox Supervisor & Tool Gateway (using `tokio` and `bollard`), enforcing command allowlists, path canonicalization, timeouts, and cgroup resource limits.
  3. **Docker Sandbox Containers** isolate both **Python** and **Rust** target workloads generated and verified during Phases 5–7.
- **Alternatives Considered:**
  - *Pure Python `subprocess` / `docker-py` inside FastAPI:* Increases backend memory usage, exposes the Docker socket directly to the Python LLM-hosting process, and risks event-loop blocking during heavy log bursts.
  - *Docker-in-Docker (DinD):* Heavy RAM/disk overhead and privileged daemon security risk on student laptops.
- **Trade-offs & Consequences:**
  - (+) Rust daemon consumes `< 30 MB` RSS with zero GC pauses and memory-safe bounds enforcement.
  - (+) Strict privilege isolation: Python agent processes never hold direct Docker socket access.
  - (+) Platform evaluates both memory-safe **Rust** and rapid-prototyping **Python** generated target projects.
  - (-) Adds Rust (`cargo`) toolchain build step alongside Python in development setup.

---

## ADR-003: PostgreSQL + Local Filesystem/Git for Data & Shared Artefact Repository
- **Status:** Accepted
- **Context:** `Report SPI-1.pdf` §8.7 mentioned a "lightweight database or structured storage", whereas `Architecture.jpeg` and `Workflow.jpeg` specify **PostgreSQL** + **Artefact Repository**.
- **Decision:** Use **PostgreSQL 16** (via Docker Compose, **SQLAlchemy 2.x Async**, and **Alembic** migrations) for relational metadata, traceability links, LangGraph checkpoints, and audit logs; pair it with **Local Filesystem + Git** repositories per project for immutable versioned documents, source code, and release packages.
- **Alternatives Considered:**
  - *SQLite only:* Lacks concurrent async write scaling during simultaneous WebSocket updates, LangGraph checkpointing, and sandbox telemetry writes.
  - *PostgreSQL + MinIO (S3 object storage):* Adds an extra container (`~300–500 MB` RAM) unnecessary for single-node local/academic prototype delivery, whereas Git natively provides commits, diffs, and SHA-1/256 provenance for code and Markdown specs.
- **Trade-offs & Consequences:**
  - (+) Zero extra object-store memory overhead; Git commit hashes integrate directly into the `REQ -> TASK -> Commit -> TC` traceability chain.
  - (+) PostgreSQL supports LangGraph's official `AsyncPostgresSaver`, `JSONB` payloads, and indexed graph traversal queries.
  - (-) Moving to multi-node cloud horizontal scaling in future work would require swapping local workspace paths for S3/EFS.

---

## ADR-004: Next.js (React + TypeScript) + Tailwind CSS + shadcn/ui + Vitest
- **Status:** Accepted
- **Context:** `Architecture.jpeg` and `Workflow.jpeg` specify a **React Observability Dashboard** covering project creation, workflow monitoring, artefact viewing, and approval gates.
- **Decision:** Build the frontend using **Next.js** (React framework, App Router, TypeScript), styled with **Tailwind CSS** and **shadcn/ui** components, using **Vite/Vitest** for fast component unit tests.
- **Technical Note on Next.js & Vite:** Next.js manages the primary application bundler, routing, and SSR/CSR runtime, while Vitest (built on Vite) provides rapid TypeScript component unit testing—harmonizing Next.js developer ergonomics with Vite-powered testing.
- **Alternatives Considered:**
  - *Plain React + Vite SPA with JavaScript:* Faster initial setup, but lacks structured file-based routing and strict compile-time TypeScript contract safety matching FastAPI Pydantic schemas.
  - *Material UI (MUI):* Heavier runtime bundle and less flexible customization for code diffs, terminal log streams, and traceability graphs.
- **Trade-offs & Consequences:**
  - (+) Strong end-to-end type safety between FastAPI OpenAPI contracts and React components.
  - (+) Accessible, clean UI primitives from `shadcn/ui` accelerate building approval modals, tables, and tabbed artefact viewers.

---

## ADR-005: LangChain / LiteLLM Multi-Provider Backend with Ollama Fallback
- **Status:** Accepted
- **Context:** `Report SPI-1.pdf` §8.3 and Week 8 Risk Management highlight API cost, rate limits, and availability as top risks, requiring a **Configurable LLM Backend** (OpenAI / Gemini / Claude / Local LLMs).
- **Decision:** Route all agent model calls through a unified **LangChain / LiteLLM** abstraction layer supporting **Google Gemini**, **OpenAI**, **Anthropic Claude**, and local **Ollama** endpoints, configured per project or per agent via environment credentials.
- **Alternatives Considered:**
  - *Hardcoding Google Gemini SDK or OpenAI SDK directly:* Creates vendor lock-in and halts project demos if a single API quota is exhausted or offline.
- **Trade-offs & Consequences:**
  - (+) Resilient evaluation: heavy reasoning stages (Architecture/Implementation) can use frontier cloud models while offline demos or unit smoke checks can fall back to local Ollama (`qwen2.5-coder`).
  - (-) Structured output parsing must be tested across providers to handle subtle JSON-mode variations uniformly.

---

## ADR-006: WebSockets for Real-Time Observability Streaming
- **Status:** Accepted
- **Context:** `Architecture.jpeg` notes `WebSockets / SSE`, while `Workflow.jpeg` highlights `WebSockets` for real-time log and state streaming.
- **Decision:** Use **FastAPI WebSockets** (`/ws/projects/{project_id}`) with sequence numbers (`seq`), replay (`since_seq`), and heartbeat ping/pong.
- **Alternatives Considered:**
  - *HTTP Short Polling:* Wastes bandwidth and introduces lag in live sandbox log terminals.
  - *Server-Sent Events (SSE):* Unidirectional (server-to-client); WebSockets match `Workflow.jpeg` directly, work cleanly with JWT query/subprotocol handshakes, and support bidirectional client keepalives/subscriptions over one persistent socket.
- **Trade-offs & Consequences:**
  - (+) Sub-500 ms log line streaming from Rust sandbox $\rightarrow$ FastAPI $\rightarrow$ Next.js terminal viewer.
  - (-) Requires explicit reconnection & sequence replay handling (`since_seq`) in the Next.js WebSocket hook.

---

## ADR-007: JWT Authentication with Project-Level Isolation
- **Status:** Accepted
- **Context:** `Report SPI-1.pdf` p. 9 explicitly includes an **Authentication** block in the Python FastAPI service layer, and `Workflow.jpeg` enforces **Security & Access Control** across observability and governance.
- **Decision:** Implement stateless **JWT Bearer Authentication** (short-lived access tokens + refresh tokens, `argon2id`/`bcrypt` password hashing) protecting all REST endpoints and WebSocket handshakes, enforcing project-owner access checks (`project.owner_id == current_user.id`).
- **Alternatives Considered:**
  - *No authentication (open localhost prototype):* Fails to model the security boundary shown in the architecture diagrams and risks unauthorized gate approvals in shared lab/mentor demos.
  - *Full Enterprise RBAC / OAuth2 SSO:* Over-engineered for a 4-student Final Year prototype (deferred to Future Scope per `02_Problem_Statement_and_Scope.md`).
- **Trade-offs & Consequences:**
  - (+) Clean audit attribution (`human_approvals.reviewer_id`, `audit_logs.actor_id`) tied to authenticated users.
  - (+) Simple enough to bootstrap with a default seeded demo user during evaluation.

---

## ADR-008: Six SDLC-Role Agents & Artefact-Driven Hand-Offs Over Conversational Mesh
- **Status:** Accepted
- **Context:** Early diary brainstorming (Weeks 1, 4, 5) considered layer-named agents (*Frontend, Backend, Database, Testing, DevOps, Security*), while finalized Semester 5 design (§5, `Architecture.jpeg`, `Workflow.jpeg`) established six end-to-end SDLC roles.
- **Decision:** Standardize strictly on the **six SDLC-role agents** (**Product & Business Analysis**, **Requirements Engineering**, **Solution Architecture**, **Implementation & Integration**, **Quality Engineering**, **Release & DevOps**), communicating strictly via typed, versioned artefacts rather than raw chat histories, with security/static checks integrated into Gate 5/6 and the Rust Execution Layer.
- **Rationale:** Organizing agents by SDLC phase mirrors real software engineering hand-offs (`Vision -> BRD -> SRS -> Architecture -> Code -> QA -> Release`), keeps prompt contexts compact by pinning upstream artefacts, and directly enables bidirectional `REQ -> ADR -> TASK -> Commit -> TC -> Evidence` traceability.
