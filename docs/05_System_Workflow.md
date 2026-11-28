# 05 — System Workflow

| Attribute | Details |
|---|---|
| **Document ID** | `DOC-05` |
| **Version** | `1.0.0` |
| **Project Title** | Multi-Agent AI Software Development Life Cycle |
| **Reference Baseline** | `Architecture.jpeg`, `Workflow.jpeg`, `Report SPI-1.pdf` (pp. 10–14) |
| **Primary Owner** | Durge Samruddhi Rajesh (Roll No. 2467) & Pawar Avika Vinod (Roll No. 2450) |

---

## 1. End-to-End 7-Phase Lifecycle Pipeline

Consistent with `Architecture.jpeg`, a project progresses from a raw user vision to validated, tested, and packaged software through **seven sequential phases**, governed by **automated validation gates**, **structured failure rework loops**, and a **mandatory Human Approval Gate**:

| Phase | Lifecycle Stage | Responsible Component / Agent | Primary Inputs Consumed | Primary Outputs Produced | Validation Gate |
|---|---|---|---|---|---|
| **Phase 1** | **Project Initiation** | **LangGraph Orchestrator** | User Product Vision, Target Stack (`python` / `rust`), LLM Config | `Project Brief` (`brief.json` / `brief.md`), initialized Git workspace & project record | **Gate 1** (Vision Completeness) |
| **Phase 2** | **Business Analysis** | **Product & Business Analysis Agent** | Project Brief, Vision, User/Stakeholder inputs | `BRD` (`brd.md` + `brd.json`: Business Goals, Stakeholders, Scope, Assumptions, Success Metrics) | **Gate 2** (BRD Schema & Goal Clarity) |
| **Phase 3** | **Requirements Engineering** | **Requirements Engineering Agent** | `BRD`, Business Goals, Existing System Info | `SRS` (`srs.md` + `requirements.json`: `REQ-*`, `NFR-*`, Use Cases, User Stories, Acceptance Criteria `AC-*`) | **Gate 3** (SRS Completeness & Testability) |
| **Phase 4** | **Solution Architecture** | **Solution Architecture Agent** | `SRS`, `NFR-*`, Technical Constraints | `Architecture Doc` (`architecture.md`), Mermaid Diagrams, `ADR-*`, `OpenAPI/Interface Contracts`, `Data Design`, Work Items (`TASK-*`) | **Gate 4** (Architecture & `REQ->ADR->TASK` Coverage) |
| **Phase 5** | **Implementation & Integration** | **Implementation & Integration Agent** | `Architecture Doc`, Interface Contracts, `TASK-*`, Detailed `REQ-*` | Python/Rust Source Modules, Code Docs, Build Scripts (`pyproject.toml` / `Cargo.toml`), Configs, Git Commits | **Gate 5** (Static Build, Lint & Unit Sanity) |
| **Phase 6** | **Testing & Verification** | **Quality Engineering Agent** | `SRS` & `AC-*`, Source Code Commits, Interface Contracts, Architecture Doc | Test Scenarios (`TC-*`), Test Data, Automated `pytest`/`cargo test` Results, `Verification Evidence`, Defect Reports | **Gate 6** (All Tests Pass & `REQ->TC` 100% Mapped) |
| **Phase 6.5** | **Human Approval Gate** | **Project Owner (HITL)** | Complete Artefact Bundle, Traceability Matrix, Quality Test Report | Formal Go / No-Go Sign-Off or Rejection with Rework Comments | **Gate 7** (Human Sign-Off) |
| **Phase 7** | **Release Preparation** | **Release & DevOps Agent** | Validated Source Code, Test Reports & Evidence, Configs, Deployment Reqs | Release Package (Build), `Dockerfile`/`compose`, Deployment Scripts, Release Notes, Deployment Verification Logs | **Terminal Check** (Release Smoke Pass) |

---

## 2. Lifecycle State Machine (With Validation Gates & Feedback Loops)

The state machine below reflects the exact lifecycle states and failure-evidence rework loops defined in `Report SPI-1.pdf` (Page 10) and `Architecture.jpeg`.

> **Gate Numbering Clarification:** In the Semester 5 `Report SPI-1.pdf` (Page 10) diagram, `Validation Gate 2` appeared twice visually and `Gate 5` was skipped in the numbering (`Gate 1 -> Gate 2 -> Gate 2 -> Gate 3 -> Gate 4 -> Gate 6 -> Gate 7`). For deterministic engineering implementation in LangGraph and PostgreSQL, this specification normalizes the seven sequential gates as **`GATE_1` through `GATE_7`** while preserving exact semantic alignment with the original diagram.

```mermaid
stateDiagram-v2
    [*] --> INITIATION : "User submits Product Vision"
    INITIATION --> GATE_1 : "Project Brief created"

    GATE_1 --> BUSINESS_ANALYSIS : "PASSED (Valid Vision)"
    GATE_1 --> FAILED_ESCALATION : "FAILED (Invalid/Empty Vision)"

    BUSINESS_ANALYSIS --> GATE_2 : "BRD generated"
    GATE_2 --> REQUIREMENTS : "PASSED"
    GATE_2 --> BUSINESS_ANALYSIS : "FAILED (Loop back with failure evidence)"

    REQUIREMENTS --> GATE_3 : "SRS & REQ-* generated"
    GATE_3 --> ARCHITECTURE : "PASSED"
    GATE_3 --> REQUIREMENTS : "FAILED (Loop back with failure evidence)"

    ARCHITECTURE --> GATE_4 : "Arch Doc, ADRs, Contracts & TASK-* created"
    GATE_4 --> IMPLEMENTATION : "PASSED"
    GATE_4 --> ARCHITECTURE : "FAILED (Loop back with failure evidence)"

    IMPLEMENTATION --> GATE_5 : "Code built & committed in Docker sandbox"
    GATE_5 --> QUALITY_ENGINEERING : "PASSED (Build & Lint OK)"
    GATE_5 --> IMPLEMENTATION : "FAILED (Compile/Lint error evidence)"

    QUALITY_ENGINEERING --> GATE_6 : "Test cases run & Verification Report generated"
    GATE_6 --> HUMAN_APPROVAL : "PASSED (All Tests Pass)"
    GATE_6 --> IMPLEMENTATION : "FAILED (Code/Logic defect evidence)"
    GATE_6 --> ARCHITECTURE : "FAILED (Contract/Design defect evidence)"

    HUMAN_APPROVAL --> GATE_7 : "User submits review decision"
    GATE_7 --> RELEASE : "PASSED (Go Decision)"
    GATE_7 --> IMPLEMENTATION : "REJECTED (Rework to Implementation)"
    GATE_7 --> REQUIREMENTS : "REJECTED (Scope/Req change)"

    RELEASE --> COMPLETED : "Release Package & Smoke Check PASSED"
    RELEASE --> IMPLEMENTATION : "FAILED (Packaging error)"

    GATE_2 --> HUMAN_ESCALATION : "Max retries exceeded"
    GATE_3 --> HUMAN_ESCALATION : "Max retries exceeded"
    GATE_4 --> HUMAN_ESCALATION : "Max retries exceeded"
    GATE_5 --> HUMAN_ESCALATION : "Max retries exceeded"
    GATE_6 --> HUMAN_ESCALATION : "Max retries exceeded"

    HUMAN_ESCALATION --> IMPLEMENTATION : "User intervention / override"
    COMPLETED --> [*]
    FAILED_ESCALATION --> [*]
```

---

## 3. Artefact Flow Swimlane Across All Six Agents

Derived directly from the Swimlane Diagram in `Report SPI-1.pdf` (Page 11), every agent interacts exclusively with the **Shared Artefact Repository** via `Fetch (reuse/reference)` and `Store / Update` operations:

```mermaid
flowchart LR
    Repo[("Shared Artefact Repository\n(PostgreSQL Metadata + Git Filesystem)")]

    subgraph A1["1. Product & Business Analysis Agent"]
        A1_IN["Consumes:\n- Business objectives\n- Market/domain context\n- Stakeholder inputs"]
        A1_OUT["Produces:\n- Product Vision / BRD\n- Problem statement\n- Business goals\n- Success metrics"]
        A1_IN --> A1_OUT
    end

    subgraph A2["2. Requirements Engineering Agent"]
        A2_IN["Consumes:\n- Product Vision / BRD\n- Business goals\n- Existing system info"]
        A2_OUT["Produces:\n- Functional reqs (REQ-*)\n- Non-functional reqs\n- Use cases & user stories\n- Acceptance criteria"]
        A2_IN --> A2_OUT
    end

    subgraph A3["3. Solution Architecture Agent"]
        A3_IN["Consumes:\n- Requirements doc (SRS)\n- Use cases & stories\n- NFRs & constraints"]
        A3_OUT["Produces:\n- Architecture doc & diagrams\n- Tech selection & ADRs\n- API/Interface contracts\n- Data design & TASK-*"]
        A3_IN --> A3_OUT
    end

    subgraph A4["4. Implementation & Integration Agent"]
        A4_IN["Consumes:\n- Architecture doc\n- API/Interface contracts\n- Detailed REQ-* & TASK-*"]
        A4_OUT["Produces:\n- Source code (Python/Rust)\n- Code documentation\n- Build scripts & configs\n- Git commits"]
        A4_IN --> A4_OUT
    end

    subgraph A5["5. Quality Engineering Agent"]
        A5_IN["Consumes:\n- Reqs & acceptance criteria\n- Source code commits\n- Interface contracts & Arch"]
        A5_OUT["Produces:\n- Test scenarios (TC-*)\n- Test data & scripts\n- Verification evidence\n- Defect reports"]
        A5_IN --> A5_OUT
    end

    subgraph A6["6. Release & DevOps Agent"]
        A6_IN["Consumes:\n- Build source artefacts\n- Test reports & evidence\n- Configs & deployment reqs"]
        A6_OUT["Produces:\n- Release package (build)\n- Deployment scripts\n- Container image / Dockerfile\n- Release notes & logs"]
        A6_IN --> A6_OUT
    end

    Repo <-->|"Fetch / Store vN"| A1
    Repo <-->|"Fetch / Store vN"| A2
    Repo <-->|"Fetch / Store vN"| A3
    Repo <-->|"Fetch / Store vN"| A4
    Repo <-->|"Fetch / Store vN"| A5
    Repo <-->|"Fetch / Store vN"| A6
```

---

## 4. Detailed Execution Sequence (Work Assignment to Quality Validation)

Aligned with the UML Sequence Diagram in `Report SPI-1.pdf` (Page 14) and extended with the Rust Sandbox Supervisor and WebSocket telemetry:

```mermaid
sequenceDiagram
    autonumber
    participant Orch as "LangGraph Orchestrator"
    participant Impl as "Implementation Agent"
    participant RustGW as "Rust Sandbox Supervisor"
    participant Docker as "Docker Sandbox Container"
    participant Repo as "Artefact Repository & Git"
    participant QA as "Quality Engineering Agent"
    participant WS as "Dashboard (WebSocket)"

    Orch->>Impl: "1. Assign work item (TASK-05 + Contracts)"
    Impl-->>Orch: "Acknowledge assignment"
    Impl->>Repo: "Fetch Architecture Doc, OpenAPI Contract & REQ-001"
    Repo-->>Impl: "Return pinned artefact versions"

    Impl->>RustGW: "2. Request sandbox (env spec: python/rust, memory/cpu cap)"
    RustGW->>Docker: "Pull/verify base image & start isolated container"
    Docker-->>RustGW: "Container ID ready"
    RustGW-->>Impl: "Sandbox ready (container_id)"

    Impl->>RustGW: "3. Execute in sandbox (write code, install deps, build)"
    RustGW->>Docker: "Run allowlisted build/compiler commands"
    Docker-->>WS: "Stream live build logs"
    Docker-->>RustGW: "Build completed (exit_code=0)"
    RustGW-->>Impl: "Build result + stdout/stderr"

    Impl->>RustGW: "4. Run unit smoke tests & linter (pytest/ruff or cargo test/clippy)"
    RustGW->>Docker: "Execute test/lint command"
    Docker-->>RustGW: "Test results & logs"
    RustGW-->>Impl: "Sanity results"

    Impl->>Repo: "5. Store artefacts (Git commit SHA, code, build logs)"
    Repo-->>Orch: "Artefacts stored (artefact_id, commit_sha)"

    Impl->>RustGW: "6. Destroy container (container_id)"
    RustGW->>Docker: "docker rm -f & prune ephemeral volume"
    Docker-->>RustGW: "Container destroyed"
    RustGW-->>Impl: "Sandbox released"

    Orch->>QA: "7. Request validation (TASK-05, artefact_id, commit_sha)"
    QA->>Repo: "Retrieve SRS acceptance criteria, contracts & code commit"
    QA->>RustGW: "Provision fresh QA Docker sandbox & run TC-12 suite"
    RustGW->>Docker: "Execute full acceptance, API & integration tests"
    Docker-->>QA: "Test execution report & coverage logs"
    QA->>Repo: "Store VerificationEvidence artefact"

    alt PASS (All assertions & coverage thresholds satisfied)
        QA-->>Orch: "8a. Return SUCCESS (Gate 6 PASSED)"
        Orch-->>WS: "Broadcast stage transition -> HUMAN_APPROVAL"
    else FAIL (Test failures or contract mismatch)
        QA-->>Orch: "8b. Return FAILURE (structured defect report + failing logs)"
        Orch-->>WS: "Broadcast Gate 6 FAILED -> Route rework to Implementation"
    end
```

---

## 5. Failure Handling, Rework Routing & Escalation Logic

When a Validation Gate fails, the orchestrator follows deterministic **root-cause routing** rather than halting silently or allowing broken code forward:

1. **Structural / Schema Gate Failure (Gates 1–4):**
   - If an agent produces malformed JSON, missing mandatory sections, or orphan IDs (e.g., a `TASK` without a parent `REQ`), the deterministic Python validator immediately rejects the output and sends the Pydantic validation error list back to the same agent (`retry_count + 1`).
2. **Build / Compiler / Linter Gate Failure (Gate 5):**
   - If `cargo build`, `cargo clippy`, `ruff`, or syntax checks fail inside the Docker sandbox, the Rust Sandbox Supervisor captures the exact compiler/linter exit code and stderr trace.
   - Orchestrator routes the failure evidence directly back to the **Implementation & Integration Agent** for targeted code repair.
3. **Verification Test Gate Failure (Gate 6):**
   - The Quality Engineering Agent classifies each defect in its `DefectReport`:
     - `CODE_DEFECT` (logic bug, missing endpoint validation, wrong status code) $\rightarrow$ Routes back to **Implementation Agent** with failing `TC-xx` details.
     - `DESIGN_CONTRACT_DEFECT` (ambiguous API schema or incompatible data design) $\rightarrow$ Routes back to **Solution Architecture Agent** (or pauses for human confirmation if scope-altering).
4. **Retry Exhaustion (`retry_count > max_retries`):**
   - Default `max_retries = 3` per stage/work-item loop.
   - Upon exhaustion, the workflow transitions to `HUMAN_ESCALATION`, freezes token spend, and surfaces the full failure history on the Dashboard Approval Console so a human engineer can edit constraints, override, or abort.

---

## 6. End-to-End Traceability Linked-Chain Flow

Matches the Linked-Chain Traceability Diagram in `Report SPI-1.pdf` (Page 12):

```mermaid
flowchart LR
    REQ1["Business Requirement\nREQ-001: User Login & Auth"] -->|"derived from"| ADR1["Architecture Decision\nADR-01: JWT + Password Hashing"]
    ADR1 -->|"implemented by"| T5["Work Item\nTASK-05: Implement Login API"]
    T5 -->|"implemented in"| C1["Code Change\nCommit a1b2c3d"]
    C1 -->|"verified by"| TC12["Test Case\nTC-12: Verify Valid & Invalid Login"]
    TC12 -->|"produces"| EV1["Verification Evidence\nPASS (Logs & Report)"]

    REQ2["Business Requirement\nREQ-002: Product Catalog CRUD"] -->|"derived from"| ADR2["Architecture Decision\nADR-02: REST APIs + PostgreSQL"]
    ADR2 -.->|"implemented by (1:N)"| T10["Work Item\nTASK-10: Add Product API"]
    ADR2 -.->|"implemented by (1:N)"| T11["Work Item\nTASK-11: Update Product API"]
    T10 -->|"implemented in"| C2["Code Change\nCommit c4d5e6f"]
    T11 -->|"implemented in"| C3["Code Change\nCommit d7e8f9a"]
    C2 -->|"verified by"| TC20["Test Case\nTC-20: Verify Add Product"]
    C3 -->|"verified by"| TC21["Test Case\nTC-21: Verify Update Product"]
    TC20 -->|"produces"| EV2["Verification Evidence\nPASS"]
    TC21 -->|"produces"| EV3["Verification Evidence\nPASS"]
```

Every transition automatically inserts edges into `traceability_links` in PostgreSQL so **Traceability Coverage** can be computed mathematically at any instant:

$$\text{Traceability Coverage (\%)} = \frac{\text{Count of } \texttt{REQ-*} \text{ linked to } \ge 1 \text{ passing } \texttt{VerificationEvidence}}{\text{Total } \texttt{REQ-*} \text{ in baseline SRS}} \times 100$$

---

## 7. Document Navigation

- Proceed to [06_Agent_Specifications.md](./06_Agent_Specifications.md) for full specifications of all six agents.
- Proceed to [07_Orchestration_Design.md](./07_Orchestration_Design.md) for the LangGraph `StateGraph` implementation model.
