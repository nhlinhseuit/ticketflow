# Phase 4 — Payment Simulation & Saga Orchestration

**Phase:** Planned
**Rule:** This file is a plan, not evidence of completion. The root `TODO.md` is the only source of task status.

## Phase objective

Deliver the bounded outcomes listed by each task. Complete tasks in dependency order and verify each one before proceeding.

## Tasks

### PAY-001 — Implement deterministic Payment Simulator with idempotent operations

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** DB-001, BKG-001
- **Optional:** No

#### Business / technical context
The Saga needs a payment dependency that can succeed, decline, delay, time out or return an ambiguous outcome reproducibly.

#### Why this task exists
A controllable simulator makes failure handling testable without a real payment provider.

#### Learning objectives
Payment state machine; idempotent side effects; external dependency simulation; deterministic tests.

#### Implementation scope
- Implement payment intent/attempt persistence.
- Support SUCCESS, DEFINITIVE_FAILURE, DELAYED and UNKNOWN outcomes.
- Use payment idempotency key so retries do not create duplicate charges.
- Allow tests to configure outcomes instead of relying only on random behavior.
- Expose status query/reconciliation operation.
- Never interpret transport timeout as definitive decline.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Same payment idempotency key produces one payment operation.
- UNKNOWN can later be reconciled to success or failure.
- The simulator can create success-with-lost-response scenario.
- Tests are deterministic and do not depend on random timing.

#### Verification plan
- Unit tests for every outcome.
- Integration test repeated authorization request with same key.
- Simulate payment accepted but response dropped; status query returns actual result.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Payment module
- simulator controls
- payment state persistence and tests

#### Learning review — explain without AI
- Why is a timeout not a payment decline?
- How does payment idempotency differ from booking idempotency?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### SAGA-001 — Implement persisted Booking Saga Orchestrator state machine

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** PAY-001, INV-001, OUT-001, INBOX-001
- **Optional:** No

#### Business / technical context
Booking spans inventory and payment steps that can fail independently and cannot be wrapped in one long database transaction.

#### Why this task exists
A persisted orchestrator provides a recoverable workflow with explicit step transitions.

#### Learning objectives
Saga orchestration; durable state machine; command/result handling; no distributed DB transaction.

#### Implementation scope
- Create saga_instances with current step, status, timestamps, retry metadata and last error.
- Implement explicit state transition logic for reserve → payment → commit → confirm.
- Persist each transition and outgoing command/event atomically with outbox where applicable.
- On successful confirmation, publish `BookingConfirmed` through the Outbox only after booking, payment and inventory states are durably consistent.
- Do not hold a PostgreSQL transaction open across HTTP/RabbitMQ calls.
- Ensure worker restart resumes from persisted state, not in-memory state.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Saga state survives API/worker restart.
- Illegal transitions are rejected.
- Each step is idempotent.
- Successful payment and inventory commit lead to one confirmed booking.
- Every step has timeout/deadline and recovery metadata.

#### Verification plan
- Integration test full successful flow.
- Stop worker between two steps and restart; Saga resumes.
- Replay same step result twice; no duplicate side effect.
- Test illegal state transition.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Saga state machine
- persistence
- orchestrator handlers and sequence tests

#### Learning review — explain without AI
- Why persist Saga state?
- Why should an orchestration step not hold a DB transaction across a network call?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### SAGA-002 — Implement Saga compensation and PAYMENT_UNKNOWN safety path

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** SAGA-001, PAY-001, EXP-001
- **Optional:** No

#### Business / technical context
Payment may fail definitively or have an ambiguous result after timeout; releasing tickets too early can oversell or leave a paid user without a ticket.

#### Why this task exists
Correct compensation is central to distributed transaction reliability.

#### Learning objectives
Compensating transactions; unknown outcomes; payment reconciliation; reservation ownership.

#### Implementation scope
- On definitive payment failure, issue idempotent inventory release and mark booking failed after release outcome.
- After the failure/compensation outcome is durably finalized, publish `BookingFailed` through Outbox for independent Read Model and Notification subscribers.
- On unknown payment result, persist PAYMENT_UNKNOWN and keep reservation protected from normal expiry.
- Query payment status using stable provider/simulator reference and idempotency key.
- On confirmed success, commit inventory; on confirmed failure, release inventory.
- Model compensation failure as retryable/persisted, not silently swallowed.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Definitive failure releases inventory once.
- Unknown outcome does not release inventory before reconciliation.
- Late success can still be reconciled safely.
- Duplicate compensation commands have no duplicate effect.
- Booking, payment and reservation states remain mutually consistent.
- `BookingConfirmed` and `BookingFailed` are published only after the corresponding business state is committed; no event announces an uncommitted outcome.

#### Verification plan
- Test decline → release.
- Test timeout + actual success → reconcile → commit.
- Test timeout + actual failure → reconcile → release.
- Test repeated release command.
- Test expiry worker racing with payment confirmation.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Compensation handlers
- PAYMENT_UNKNOWN state handling and race tests

#### Learning review — explain without AI
- Which failures are safe to compensate immediately?
- What is the risk of treating timeout as failure?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### REC-001 — Implement Saga timeout detection, payment reconciliation and stuck-work alerts

- **Area:** Backend/Observability
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** SAGA-002
- **Optional:** No

#### Business / technical context
A Saga may remain pending because a worker, broker or payment dependency failed.

#### Why this task exists
Durable reconciliation prevents silent stuck workflows and supports operator recovery.

#### Learning objectives
Recovery worker; idempotent reconciliation; operational alerting; deadline policy.

#### Implementation scope
- Implement periodic scanner for overdue Saga steps and PAYMENT_UNKNOWN records.
- Use conditional claim/lease so multiple workers do not reconcile the same item concurrently.
- Retry status lookup with bounded schedule.
- Escalate to alert/manual review after configured deadline; do not invent final payment state.
- Record attempt count, next attempt, last error and trace/correlation identifiers.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Stuck Saga is detected within configured scan interval plus processing time.
- Multiple workers do not corrupt the same Saga.
- Reconciliation is safe to run repeatedly.
- Overdue unknown payment raises an observable alert.

#### Verification plan
- Create an intentionally stuck Saga and verify scanner detects it.
- Run two scanners concurrently.
- Verify a resolved payment stops further reconciliation.
- Verify unresolved case is surfaced for operator action.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Reconciliation worker
- stuck-work query/index
- alert event and runbook entry

#### Learning review — explain without AI
- Why is alerting different from automatic failure marking?
- What makes reconciliation idempotent?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.
