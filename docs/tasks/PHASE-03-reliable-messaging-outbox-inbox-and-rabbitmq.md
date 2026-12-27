# Phase 3 — Reliable Messaging: Outbox, Inbox & RabbitMQ

**Phase:** Planned
**Rule:** This file is a plan, not evidence of completion. The root `TODO.md` is the only source of task status.

## Phase objective

Deliver the bounded outcomes listed by each task. Complete tasks in dependency order and verify each one before proceeding.

## Tasks

### MSG-001 — Define versioned message envelope and RabbitMQ topology

- **Area:** Backend/Infra
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** PLAN-003, INFRA-001
- **Optional:** No

#### Business / technical context
Messages need identity, correlation, routing and schema evolution rules before producers and consumers are implemented.

#### Why this task exists
A consistent envelope enables tracing, deduplication, replay and safe evolution.

#### Learning objectives
Event-driven architecture; message envelopes; routing keys; schema versioning; durable topology; command queues vs Pub/Sub; independent subscribers and fan-out.

#### Implementation scope
- Define messageId, messageType, schemaVersion, occurredAtUtc, correlationId, causationId, aggregateId and payload.
- Define separate topology for commands and domain events:
  - `ticketflow.commands` direct exchange and durable `booking.commands` work queue for competing Booking Command Workers.
  - `ticketflow.domain-events` topic exchange for business facts after commit.
- Define three independent durable subscriber queues bound to `ticketflow.domain-events`:
  - `readmodel.queue` → Read Projection Worker.
  - `notification.queue` → Notification Worker/intake.
  - `ticket-issuance.queue` → Ticket Issuance Worker.
- Define bindings: `BookingConfirmed` fans out to all three; `BookingFailed` and `ReservationExpired` fan out to Read Model and Notification; `TicketIssued` fans out to Read Model and Notification. Use versioned routing keys (e.g. `booking.confirmed.v1`) or a documented stable routing convention.
- Define each subscriber's independent inbox/deduplication scope, retry policy, DLQ and ownership. A subscriber outage must not block delivery to the other subscriber queues.
- Document producers, consumers, event ownership, queue durability, persistent delivery, dead-letter behavior and message ordering limitations.
- Keep public integration contracts separate from internal domain events.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Every event has stable message ID and version.
- Every queue has documented producer, consumer, retry and DLQ behavior.
- Command work distribution is demonstrably distinct from domain-event Pub/Sub.
- `BookingConfirmed` is routed to three separate queues: `readmodel.queue`, `notification.queue` and `ticket-issuance.queue`; one subscriber cannot consume another subscriber's copy.
- A stopped/failed subscriber does not prevent messages being enqueued for the other subscriber queues.
- Correlation and causation IDs can be carried through the flow.
- JSON examples validate against agreed contracts.

#### Verification plan
- Contract tests validate representative message examples.
- Start RabbitMQ and inspect declared exchange/queue topology.
- Publish one `BookingConfirmed` sample event and independently consume one copy from each of the three subscriber queues.
- Stop one subscriber/leave its queue unconsumed; publish another event and verify other subscriber queues still receive their copies.
- Publish `TicketIssued` and verify it routes only to Read Model and Notification queues, not Ticket Issuance.
- Verify command queue semantics separately using competing consumers.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Shared message contracts
- envelope serializer and topology documentation

#### Learning review — explain without AI
- Why are correlationId and causationId different?
- Why version event contracts?
- Why do independent Pub/Sub subscribers need separate queues instead of sharing one queue?
- What is the difference between a command queue and a domain-event topic exchange?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### OUT-001 — Implement reusable transactional Outbox persistence for module transactions

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** MSG-001, DB-001, BKG-001
- **Optional:** No

#### Business / technical context
A database commit followed by a broker publish can lose an event if the process crashes between the two writes.

#### Why this task exists
Persisting business state and an outbox row in one transaction closes the dual-write gap.

#### Learning objectives
Transactional Outbox; atomic commit; at-least-once delivery; event publication boundary.

#### Implementation scope
- Create outbox table with message ID, type, version, payload, timestamps, attempts, next-attempt and published timestamp.
- Write outbox rows in the same DB transaction as the relevant business state change.
- Keep the Outbox persistence contract reusable by each module that owns a durable state transition; initial producers are Booking/Inventory, and TICKET-001 later reuses it for ticket records + `TicketIssued`.
- Keep broker publishing outside the business transaction.
- Add indexes for unpublished rows and bounded batch scans.
- Do not claim exactly-once delivery.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- If business transaction rolls back, outbox row is absent.
- If business transaction commits, outbox row exists.
- Outbox state can be recovered after app restart.
- Outbox writes share the exact transaction connection/transaction with business writes.
- The same Outbox mechanism can be invoked by the Ticket module without writing directly to another module's tables.

#### Verification plan
- Integration test commit and rollback cases.
- Inspect transaction scope in code.
- Stop RabbitMQ and verify committed outbox rows remain pending.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Outbox schema
- persistence abstraction and transaction integration

#### Learning review — explain without AI
- What failure window does Outbox close?
- Why does Outbox still allow duplicates?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### OUT-002 — Implement Outbox Relay with publisher confirms and bounded retry

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** OUT-001, MSG-001, INFRA-001
- **Optional:** No

#### Business / technical context
Outbox records must be published reliably without holding business transactions open.

#### Why this task exists
A separate relay decouples database commit from broker availability and supports recovery.

#### Learning objectives
Polling publisher; publisher confirms; SKIP LOCKED; lease/claim; retry scheduling.

#### Implementation scope
- Implement a Worker relay that claims a bounded batch of due unpublished rows.
- Publish persistent messages to RabbitMQ with message ID and correlation headers.
- Relay supports the Outbox records produced by Booking, Inventory and (when introduced) Ticket module in the shared modular-monolith database; extracted services will own their own relay/database later.
- Wait for publisher confirmation before marking published.
- Make claim/release behavior safe across multiple relay instances.
- Use bounded exponential retry with jitter and expose failed/oldest pending rows.
- Handle crash after broker confirm but before published marker as duplicate delivery.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- RabbitMQ outage leaves rows pending and relay recovers after broker returns.
- Relay marks published only after confirmation.
- Multiple relay instances do not corrupt row state.
- Crash after publish may duplicate but does not lose the event.
- No unbounded tight retry loop.

#### Verification plan
- Stop RabbitMQ, create outbox event, verify pending count increases, restart broker and verify delivery.
- Inject crash between confirm and DB update; verify duplicate delivery is tolerated downstream.
- Run two relays concurrently and verify rows are eventually published.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Outbox relay worker
- publisher-confirm handling
- retry schedule and metrics

#### Learning review — explain without AI
- Why is publisher confirm required?
- What happens if the relay crashes after confirm but before marking published?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### INBOX-001 — Implement idempotent consumer Inbox/deduplication

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** OUT-002, MSG-001
- **Optional:** No

#### Business / technical context
RabbitMQ can redeliver messages, especially after a consumer commits work but crashes before ACK.

#### Why this task exists
The consumer must prevent duplicate business side effects while accepting at-least-once delivery.

#### Learning objectives
Inbox pattern; deduplication; atomic consumer transaction; manual ACK ordering.

#### Implementation scope
- Create processed_messages/inbox table with unique consumer name + message ID.
- Check/insert inbox record in the same transaction as consumer business side effect.
- ACK only after database commit.
- On duplicate delivery, acknowledge without repeating side effects.
- Handle poison payload separately from transient database failure.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Same message delivered repeatedly produces one business side effect.
- Crash before commit causes redelivery and eventual processing.
- Crash after commit before ACK causes redelivery but no duplicate side effect.
- ACK is never sent before durable commit.

#### Verification plan
- Integration test duplicate message IDs.
- Inject crash at before-commit and after-commit/before-ACK boundaries.
- Inspect inbox unique constraint and transaction boundary.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Inbox persistence
- consumer helper and failure-boundary tests

#### Learning review — explain without AI
- Why must inbox insert and business effect share a transaction?
- Why is broker delivery still at-least-once?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.
