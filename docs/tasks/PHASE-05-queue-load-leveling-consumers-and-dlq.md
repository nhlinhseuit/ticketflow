# Phase 5 — Queue Load Leveling, Consumers & DLQ

**Phase:** Planned
**Rule:** This file is a plan, not evidence of completion. The root `TODO.md` is the only source of task status.

## Phase objective

Deliver asynchronous booking, scale-safe command consumption, independent domain-event subscribers for Ticket Issuance and Notification, and bounded failure handling. Complete tasks in dependency order and verify each one before proceeding.

## Tasks

### QUEUE-001 — Make booking acceptance asynchronous through Outbox-backed command queue

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** BKG-001, OUT-002, SAGA-001
- **Optional:** No

#### Business / technical context
A Flash Sale can create a sudden burst that should not force every request to execute the full booking workflow synchronously.

#### Why this task exists
Queue load leveling separates request acceptance from processing capacity and provides a durable backlog.

#### Learning objectives
HTTP 202; command queue; admission control; queue depth; eventual status polling.

#### Implementation scope
- POST /bookings validates request and idempotency, stores booking intent and BookingRequested outbox record atomically.
- Return 202 Accepted with bookingId and status QUEUED.
- Outbox relay publishes BookingRequested to RabbitMQ.
- Worker starts/advances Saga and updates booking state.
- Expose GET booking status; document eventual consistency and client polling guidance.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Accepted booking is durably represented in DB/outbox before 202 is returned.
- Broker outage does not lose accepted work.
- Client can retrieve status by booking ID.
- Queue delay is visible and not confused with booking success.

#### Verification plan
- Stop RabbitMQ, POST booking, verify 202 and outbox row; restart RabbitMQ and verify processing.
- Verify duplicate Idempotency-Key returns same booking.
- Verify status transitions QUEUED → processing → terminal.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Asynchronous booking acceptance
- command message and status endpoint

#### Learning review — explain without AI
- Why return 202 rather than 200 confirmed?
- What is the boundary between accepted and completed?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### QUEUE-002 — Scale competing consumers and configure RabbitMQ prefetch/backpressure

- **Area:** Backend/Infrastructure
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** QUEUE-001, INBOX-001
- **Optional:** No

#### Business / technical context
One worker may not process a Flash Sale backlog fast enough, but unlimited consumers can overload PostgreSQL.

#### Why this task exists
Competing consumers increase throughput while prefetch and concurrency limits protect downstream resources.

#### Learning objectives
Competing consumers; prefetch; backpressure; throughput vs contention; queue partitioning.

#### Implementation scope
- Run multiple worker instances consuming the same queue.
- Configure manual ACK and bounded prefetch.
- Bound consumer concurrency against DB connection budget.
- Measure queue depth, oldest message age and processing rate.
- Preserve idempotency and inventory invariants under parallel processing.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- More workers improve throughput until a measured bottleneck is reached.
- Database pool is not exhausted by unbounded consumers.
- Duplicate delivery does not duplicate side effects.
- No event ordering guarantee is assumed unless explicitly designed.

#### Verification plan
- Benchmark 1, 2, 4 workers against same workload.
- Record throughput, queue lag, DB connections and p95/p99.
- Kill one worker during processing and verify recovery.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Worker concurrency configuration
- queue metrics and benchmark notes

#### Learning review — explain without AI
- Why can increasing worker count reduce overall performance?
- What does prefetch control?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### TICKET-001 — Implement Ticket Issuance Worker and TicketIssued event

- **Area:** Backend / Messaging
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** SAGA-002, MSG-001, OUT-002, INBOX-001
- **Optional:** No

#### Business / technical context
A confirmed booking must produce a durable ticket record for each General Admission ticket purchased. Booking confirmation and ticket creation are separate steps so a ticketing failure cannot roll back a confirmed booking.

#### Why this task exists
It gives the ticketing domain a real downstream Pub/Sub subscriber and demonstrates idempotent issuance, independent consumer failure, and a second Outbox producer (`TicketIssued`).

#### Learning objectives
Pub/Sub fan-out; independent subscriber queues; idempotent consumer; consumer Inbox; unique business constraints; transactional Outbox from a downstream module; QR/token issuance; eventual consistency.

#### Implementation scope
- Implement `ticket-issuance.queue` as a durable subscriber queue bound to `BookingConfirmed` on `ticketflow.domain-events`.
- Implement a Ticket Issuance Worker/consumer as an inbound adapter that invokes the Ticket module application use case; keep business logic out of RabbitMQ consumer code.
- Verify the originating booking is confirmed using the trusted event contract / approved application boundary; do not directly read another module's tables.
- Create exactly one ticket record per purchased quantity, using a stable ordinal within the booking and a unique constraint such as `(booking_id, ticket_ordinal)`.
- Generate a non-guessable ticket identifier and QR payload for the local demo. Do not log QR secrets/tokens. Real gate scanning, PDF rendering and third-party ticket validation are out of scope.
- In one Ticket-module database transaction, persist issued ticket records, the consumer Inbox/deduplication record and a `TicketIssued` Outbox event.
- Publish `TicketIssued` through the existing Outbox Relay to `ticketflow.domain-events`; it is consumed independently by Read Model and Notification.
- Expose a minimal ticket query contract for the owning attendee (or include a minimal delivery-safe ticket summary in the event); do not expose secret QR material in public listing endpoints.

#### Out of scope
- Real venue gate scanning, staff scanner app, PDF ticket rendering, seat assignment and resale.
- Exactly-once broker delivery or exactly-once external email delivery.
- Do not implement unrelated tasks or start the next task automatically.
- Do not silently change approved event contracts or module ownership.

#### Acceptance criteria
- A `BookingConfirmed` event produces exactly `booking.quantity` ticket records.
- Duplicate event delivery does not create duplicate ticket records.
- Unique `(booking_id, ticket_ordinal)` constraint protects issuance even if Inbox handling is accidentally retried.
- Ticket records and `TicketIssued` Outbox event commit atomically with the Inbox record.
- Crash after DB commit but before RabbitMQ ACK causes redelivery but no duplicate ticket side effect.
- Ticket issuance failure does not reverse or mutate the confirmed booking; it remains retryable/observable.
- `TicketIssued` is routed to `readmodel.queue` and `notification.queue`, not back to `ticket-issuance.queue`.

#### Verification plan
- Publish `BookingConfirmed` for quantity 3; verify exactly 3 tickets and one `TicketIssued` event.
- Redeliver the same event; verify ticket count remains 3.
- Inject crash after DB commit but before ACK; verify redelivery remains idempotent.
- Force ticket persistence rollback; verify neither tickets nor `TicketIssued` Outbox event persist.
- Verify a Ticket Issuance consumer failure does not prevent Notification and Read Model queues from receiving the original `BookingConfirmed` copy.
- Verify QR payloads are unique and are not written to application logs.

#### Expected output / artifacts
- Ticket module schema/use case
- `ticket-issuance.queue` and consumer
- Ticket Issued Outbox event
- Tests and a short sequence diagram

#### Learning review — explain without AI
- Why is ticket issuance asynchronous after booking confirmation?
- Why are Inbox deduplication and a unique ticket constraint both useful?
- Why does Ticket Issuance need its own queue rather than sharing Notification's queue?
- What happens if ticket issuance is down for ten minutes?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### NOTIF-001 — Implement Notification subscriber with email and in-app delivery

- **Area:** Backend / Messaging
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** TICKET-001, MSG-001, INBOX-001
- **Optional:** No

#### Business / technical context
Attendees need timely booking/payment updates and must receive their issued ticket details. Notification delivery must not become part of the booking transaction.

#### Why this task exists
It adds a realistic second/third Pub/Sub subscriber and teaches durable notification intent, idempotency, external-provider failure and the limits of exactly-once side effects.

#### Learning objectives
Pub/Sub; independent consumers; idempotent notification intake; delivery state; SMTP adapter; retry/backoff; provider failure; at-least-once external side effects; in-app notification persistence.

#### Implementation scope
- Implement `notification.queue` as an independent durable subscriber bound to approved domain events.
- Subscribe to `BookingConfirmed`, `BookingFailed`, `ReservationExpired` and `TicketIssued`; define the exact template and channel behavior for each event.
- In one database transaction, persist the consumer Inbox marker and notification delivery intents / in-app notification records with a unique deduplication key (e.g. message ID + channel + recipient).
- Implement an email adapter using SMTP. Add Mailpit to local Docker Compose as a development/test SMTP sink; do not require a real email provider or credentials.
- Implement a bounded dispatcher for pending email deliveries. Persist attempts, next-attempt time, last error and delivery status. In-app notifications are stored and exposed through a minimal user-scoped query endpoint.
- Retry transient SMTP/provider errors with bounded exponential backoff and jitter; route permanently failing/exhausted deliveries to a notification failure/DLQ workflow or explicit FAILED state with operator visibility.
- Keep notification failures isolated: they must never roll back a confirmed booking, release inventory or block Ticket Issuance/Read Model subscribers.
- Document the unavoidable crash window: SMTP may accept an email before the worker records SENT; a restart can cause duplicate email. Do not claim exactly-once email delivery. Use provider idempotency only if a future provider supports it.
- Keep recipient PII and QR payloads out of logs and metric labels.

#### Out of scope
- SMS, push notifications, marketing campaigns, templating platform and production email provider integration.
- Exactly-once SMTP delivery.
- Do not implement unrelated tasks or start the next task automatically.

#### Acceptance criteria
- The Notification consumer has its own queue and Inbox scope; it does not compete with Ticket Issuance or Read Model for one shared queue.
- One domain event produces at most one notification intent per configured channel/recipient.
- BookingConfirmed can create an in-app confirmation; TicketIssued can create an email with ticket details/link and an in-app ticket-ready notification. BookingFailed/ReservationExpired create appropriate failure/expiry notifications.
- Email delivery status and attempts are persisted.
- Mailpit receives a test email in local integration tests.
- Notification worker outage does not block other subscriber queues or mutate booking/inventory state.
- Retry is bounded and exhausted deliveries are visible.
- Documentation clearly states that SMTP external delivery can be duplicated in the crash-after-send-before-mark-SENT window.

#### Verification plan
- Publish one `BookingConfirmed`; verify Notification and Ticket Issuance queues each receive their own message copy.
- Consume duplicate `TicketIssued`; verify one email intent and one in-app notification per configured recipient/channel.
- Verify Mailpit receives the expected email and ticket reference.
- Stop Mailpit/SMTP; verify delivery remains pending and retries are bounded; restore it and verify recovery.
- Stop Notification consumer; publish `BookingConfirmed`; verify Ticket Issuance and Read Model queues still receive messages.
- Simulate crash after SMTP acceptance but before status update; verify the documented possible duplicate and ensure no duplicate notification intent is created.

#### Expected output / artifacts
- Notification module and persistence
- `notification.queue` subscriber
- Email + in-app adapters
- Mailpit local service configuration
- Delivery retry policy and runbook

#### Learning review — explain without AI
- Why does a notification subscriber need its own queue?
- Why persist notification intent before dispatching email?
- Why can SMTP delivery not be honestly claimed as exactly once?
- Why must notification failure not affect booking correctness?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### DLQ-001 — Implement bounded retry, delayed retry and Dead Letter Queue handling

- **Area:** Backend/Infrastructure
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** QUEUE-002, MSG-001
- **Optional:** No

#### Business / technical context
Transient failures need retry, but poison messages must not loop forever or block healthy messages.

#### Why this task exists
Bounded retry and DLQ make failure visible and operator-recoverable.

#### Learning objectives
Retry taxonomy; exponential backoff; jitter; dead-letter exchange; replay safety.

#### Implementation scope
- Classify transient, permanent/business and unknown errors.
- Implement bounded retry with exponential backoff and jitter for retryable failures.
- Configure retry queue/delay strategy and DLQ routing.
- Include original message ID, error code, attempt count and correlation IDs.
- Document safe replay procedure after root cause is fixed.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Transient failure retries within configured limit.
- Permanent/poison message reaches DLQ.
- No immediate infinite requeue loop.
- Replay preserves message identity or records replay lineage and remains idempotent.

#### Verification plan
- Inject transient handler failure then recovery.
- Publish malformed/poison message and verify DLQ.
- Verify retry count and alert metric.
- Replay a corrected message in a controlled integration test.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Retry policy
- RabbitMQ DLQ topology
- consumer error classification and replay runbook

#### Learning review — explain without AI
- Why shouldn't every exception be retried?
- Why must DLQ replay still be idempotent?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.
