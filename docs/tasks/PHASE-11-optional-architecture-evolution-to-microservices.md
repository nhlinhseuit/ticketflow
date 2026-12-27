# Phase 11 — Optional Architecture Evolution to Microservices

**Phase:** Planned
**Rule:** This file is a plan, not evidence of completion. The root `TODO.md` is the only source of task status.

## Phase objective

Deliver the bounded outcomes listed by each task. Complete tasks in dependency order and verify each one before proceeding.

## Tasks

### ARCH-EX-001 — Write service-extraction ADR based on measured ownership and bottlenecks

- **Area:** Architecture
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** TEST-005
- **Optional:** Yes — only after core project is complete

#### Business / technical context
The project may benefit from independently deployable Inventory or Payment services, but extraction should not be automatic.

#### Why this task exists
A Technical Lead should justify distributed-system complexity using workload, ownership and operational needs.

#### Learning objectives
Modular monolith evolution; bounded contexts; data ownership; operational trade-offs.

#### Implementation scope
- Review module boundaries and measured bottlenecks.
- Compare staying modular monolith vs extracting Inventory vs Payment.
- Record network failure, deployment, data consistency and on-call costs.
- Choose no extraction if evidence does not justify it.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- ADR contains evidence and alternatives.
- Extraction is explicitly optional and does not block core completion.
- Decision does not claim scalability without measurements.

#### Verification plan
- Review metrics/test reports and ADR with a human.
- Ensure selected extraction has a clear acceptance criterion.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- ADR for architecture evolution decision

#### Learning review — explain without AI
- What concrete problem does extraction solve?
- What new failure modes does it introduce?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### MS-001 — Extract Inventory into an independently deployable service (optional)

- **Area:** Backend/Architecture
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** ARCH-EX-001
- **Optional:** Yes — only after core project is complete

#### Business / technical context
Inventory may need separate deployment, scaling or ownership after the monolith baseline is measured.

#### Why this task exists
The extraction demonstrates service boundary evolution while preserving reservation invariants.

#### Learning objectives
Strangler extraction; service contracts; database ownership; distributed communication; outbox per service.

#### Implementation scope
- Move Inventory module behind an explicit service contract.
- Create Inventory API or command transport.
- Give Inventory its own database/schema ownership strategy.
- Preserve atomic reservation and outbox inside Inventory transaction.
- Add timeout, retry, idempotency and tracing at service boundary.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- No other service accesses Inventory tables directly.
- All concurrency invariants still pass.
- Network failures have explicit outcomes and recovery.
- Deployment and migration instructions are documented.

#### Verification plan
- Run same overselling suite against extracted service.
- Inject network timeout and verify reservation state remains correct.
- Compare latency and operational complexity to monolith baseline.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Inventory Service
- contract tests
- deployment config and ADR follow-up

#### Learning review — explain without AI
- Which responsibilities moved and which stayed in Booking?
- How does the outbox ownership change?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### MS-002 — Extract Payment into an independently deployable service (optional)

- **Area:** Backend/Architecture
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** ARCH-EX-001, PAY-001, SAGA-002
- **Optional:** Yes — only after core project is complete

#### Business / technical context
Payment may require independent deployment, secrets boundary or failure isolation.

#### Why this task exists
The extraction exercises external dependency uncertainty and Saga integration at a real service boundary.

#### Learning objectives
Service isolation; payment idempotency; status reconciliation; contract versioning; operational security.

#### Implementation scope
- Move Payment module to separate API/worker and database ownership.
- Keep payment idempotency and status query semantics.
- Integrate Booking Saga through versioned contract and timeout-aware transport.
- Keep payment-sensitive data out of logs and telemetry.
- Document how unknown payment is reconciled.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Payment service can deploy independently.
- Retries cannot duplicate payment effects.
- Timeout results remain UNKNOWN until reconciliation.
- Saga integration and end-to-end tests pass.

#### Verification plan
- Run payment failure/unknown/reconciliation suite.
- Kill Payment service mid-operation and verify recovery.
- Run contract compatibility tests.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Payment Service
- contracts
- tests and extraction ADR update

#### Learning review — explain without AI
- Why might Payment deserve a separate failure boundary?
- What data must never appear in application logs?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

## Optional learning lab — Event Sourcing (not part of the core backlog)

This is a bounded learning exercise, not a requirement to convert TicketFlow's booking/inventory source of truth to Event Sourcing. Build a small isolated sample aggregate (for example, a demo ticket wallet or a copy of a booking aggregate) with an append-only event store. Implement event append, optimistic stream-version checks, replay to rebuild current state and one projection. Compare it with the core TicketFlow design (state-based persistence + Transactional Outbox + CQRS read projection).

**Verification:** create a stream, append several events, rebuild state from an empty projection, replay again idempotently, and verify the rebuilt state matches the expected aggregate state. Document event schema evolution and the operational cost of replay. Do not change core Booking/Inventory persistence as part of this lab.
