# Phase 2 — Core Domain, Booking & Inventory Correctness

**Phase:** Planned
**Rule:** This file is a plan, not evidence of completion. The root `TODO.md` is the only source of task status.

## Phase objective

Deliver the bounded outcomes listed by each task. Complete tasks in dependency order and verify each one before proceeding.

## Tasks

### DB-001 — Create database schemas, EF Core migrations and persistence baseline

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** BE-001, INFRA-001
- **Optional:** No

#### Business / technical context
The domain requires durable booking, event, inventory, reservation and payment records with explicit ownership.

#### Why this task exists
A clear schema makes invariants and transactions inspectable and provides a stable foundation for later messaging.

#### Learning objectives
Relational modeling; EF Core migrations; unique/check constraints; schema ownership.

#### Implementation scope
- Design initial tables for events, event_inventory, bookings, reservations, payments and idempotency records.
- Use PostgreSQL schemas or clearly prefixed tables to mark module ownership.
- Add check constraints for positive quantities and non-negative counters.
- Add indexes for event lookup, booking history and expiry scans.
- Use EF Core/Npgsql for normal persistence; keep hot-path SQL explicit where necessary.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Migrations apply from an empty database.
- All quantity constraints are represented in the database where practical.
- Expiry query has a supporting partial index for eligible HELD reservations.
- No module directly queries another module's tables except through an explicitly approved shared transaction boundary.

#### Verification plan
- dotnet ef database update using the documented startup project.
- Inspect PostgreSQL schema and indexes.
- Test migration from empty database and a second idempotent update.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- EF Core model configurations
- migrations and schema documentation

#### Learning review — explain without AI
- Which invariants belong in database constraints vs application logic?
- Why is expires_at indexed with a state predicate?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### EVT-001 — Implement event creation and public event query APIs

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** DB-001, BE-001
- **Optional:** No

#### Business / technical context
Users need to browse events before attempting a booking.

#### Why this task exists
This provides the first vertical slice and a read workload for later caching/CQRS work.

#### Learning objectives
REST resource design; validation; pagination; module ownership; UTC timestamps.

#### Implementation scope
- Implement create/update event for an administrative path or seed-only workflow.
- Implement paginated event listing and event detail.
- Create inventory capacity when an event is published.
- Validate capacity and sale window.
- Return display availability clearly labeled as non-authoritative.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Event APIs have validation and consistent error responses.
- Pagination is bounded.
- Event creation initializes inventory exactly once.
- A public read never grants a booking reservation.

#### Verification plan
- API integration tests for create/list/detail/validation.
- Try invalid capacity and unknown event IDs.
- Verify event list ordering and pagination.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Event application module
- endpoints and API tests

#### Learning review — explain without AI
- Why is displayed availability not a promise that a ticket can be reserved?
- Where is the source of truth for event capacity?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### INV-001 — Implement atomic inventory reservation and overselling protection

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** DB-001
- **Optional:** No

#### Business / technical context
5,000 users may attempt to reserve 100 tickets at almost the same time. A read-then-write flow can oversell.

#### Why this task exists
Correctness comes before throughput. PostgreSQL must atomically decide whether enough inventory remains.

#### Learning objectives
Race conditions; conditional UPDATE; row-level locks; transaction boundaries; hot-row contention; Hexagonal Architecture; inbound/outbound ports and adapters.

#### Implementation scope
- Implement a single-row-per-event baseline inventory model.
- Use conditional UPDATE: decrement available and increment held only when available_quantity >= requested quantity.
- Insert reservation in the same PostgreSQL transaction as the inventory update.
- Enforce available + held + sold = total and non-negative quantities.
- Use explicit SQL via Npgsql/Dapper where that makes locking behavior clearer.
- Keep payment/network calls outside this transaction.
- Implement reservation as an Application use case exposed through an inbound port (e.g. `IReserveInventoryUseCase`).
- Define an outbound persistence port (e.g. `IInventoryRepository` or a transaction-aware inventory persistence boundary) and implement it with a PostgreSQL/Npgsql adapter.
- Keep domain invariants independent of ASP.NET Core, EF Core and Npgsql; API/worker entry points invoke the use case rather than implementing inventory rules.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Concurrent attempts against a 100-ticket event never create more than 100 active holds or sales.
- A failed inventory update creates no reservation.
- Reservation insert failure rolls back the inventory update.
- The inventory invariant holds after every test run.
- The use case can be unit-tested with a fake outbound adapter without PostgreSQL.
- API/Worker inbound adapters invoke the same inventory application use case.
- Lock wait and transaction duration can be observed or measured.

#### Verification plan
- Integration test: 5,000 concurrent attempts to reserve one ticket each against capacity 100; successful active holds + sold must be <=100.
- Test quantity greater than remaining capacity.
- Force reservation insert failure and verify inventory rollback.
- Query invariant after test.
- Unit-test the application use case using a fake repository/clock adapter.
- Verify API and any internal consumer call the same inbound use case, not duplicate business logic.
- Record transaction p50/p95/p99 and PostgreSQL lock waits; do not treat k6 response time as lock-wait measurement.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Atomic inventory use case
- reservation persistence
- concurrency integration tests

#### Learning review — explain without AI
- Why is SELECT-then-UPDATE unsafe?
- What exactly does the conditional UPDATE guarantee?
- What bottleneck can one inventory row create?
- Identify the inbound port, outbound port and concrete adapter in the implementation.
- What would change if PostgreSQL were replaced while keeping the use case unchanged?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### BKG-001 — Implement booking request lifecycle and API idempotency

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** EVT-001, INV-001
- **Optional:** No

#### Business / technical context
Clients may retry after a network timeout and accidentally create duplicate bookings.

#### Why this task exists
Idempotency makes retry safe and provides a stable booking identifier for asynchronous processing.

#### Learning objectives
Idempotency keys; request fingerprinting; uniqueness; command/query status model.

#### Implementation scope
- Implement POST /bookings and GET /bookings/{id}.
- Require an Idempotency-Key for booking creation.
- Persist key, user/anonymous scope, operation, payload hash and booking ID.
- Return the same booking result for a repeated key and identical payload.
- Reject the same key with a different payload as conflict.
- Define initial booking state and transition rules.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- 10 identical retries create exactly one booking intent.
- Same key with a different payload returns 409.
- Concurrent requests using the same key do not create duplicates.
- Responses include a stable booking ID and current status.

#### Verification plan
- Integration test sequential and concurrent duplicate requests.
- Inspect database unique constraint.
- Verify replay returns the original booking ID.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Booking API
- idempotency persistence and integration tests

#### Learning review — explain without AI
- Why is an idempotency key not enough without a unique database constraint?
- Why store a request hash?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### EXP-001 — Implement Reservation Expiry Worker with race-safe state transition

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** INV-001, DB-001
- **Optional:** No

#### Business / technical context
A HELD reservation must stop consuming inventory after its hold deadline, but expiry may race with payment confirmation.

#### Why this task exists
A durable worker recovers expired holds even if the API process is stopped.

#### Learning objectives
BackgroundService; polling; SKIP LOCKED; conditional state changes; UTC/clock abstraction.

#### Implementation scope
- Implement a .NET Worker Service polling expired HELD reservations in bounded batches.
- Claim candidates using row locking/SKIP LOCKED or an equivalent atomic claim strategy.
- Within one transaction, transition HELD to EXPIRED, decrement held and increment available, and write an expiry outbox event.
- Do not expire PAYMENT_PENDING or PAYMENT_UNKNOWN blindly.
- Use IClock/TimeProvider abstraction for deterministic tests.
- Add the partial index matching the polling predicate.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Two workers cannot release the same reservation twice.
- A reservation already committed/released is not expired.
- A payment-unknown reservation is not automatically released.
- Inventory and reservation state update atomically.
- Worker supports graceful shutdown and batch limits.

#### Verification plan
- Create an expired HELD reservation and verify worker releases quantity once.
- Run two workers concurrently against the same expired rows.
- Race expiry against commit; exactly one legal state transition wins.
- Stop and restart worker; remaining expired rows are eventually processed.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Expiry worker
- polling query/index
- deterministic worker tests

#### Learning review — explain without AI
- Why is Redis TTL not the source of truth?
- Why must release and state transition be one transaction?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.
