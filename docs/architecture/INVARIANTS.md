# System Invariants

These are requirements, not evidence of implemented behavior. Legal guards are defined in [STATE_MACHINES.md](STATE_MACHINES.md). Every numbered invariant maps below to existing task IDs in [TODO](../../TODO.md) and their phase specifications.

## Inventory definitions

Quantities count tickets, not booking rows. In a coherent committed PostgreSQL snapshot for each event:

- `total_quantity`: configured capacity.
- `available_quantity`: capacity neither held nor sold.
- `held_quantity = active_held_quantity`: sum of reservation quantities in HELD, PAYMENT_PENDING and PAYMENT_UNKNOWN, including elapsed but not yet transitioned holds.
- `sold_quantity`: sum of COMMITTED reservation quantities. Booking finalization may still be catching up; committed inventory is already unavailable.
- RELEASED/EXPIRED reservations contribute neither held nor sold quantity. Issued tickets represent sold inventory and do not consume capacity again.

| ID | Invariant |
|---|---|
| INV-01 | `available_quantity + held_quantity + sold_quantity = total_quantity`; every quantity is a non-negative integer. |
| INV-02 | `sold_quantity + active_held_quantity <= total_quantity`. Reservation quantities are positive; held/sold counters reconcile to reservation quantities as defined above. |
| INV-03 | PostgreSQL alone authorizes allocation with an atomic conditional update requiring sufficient availability. Counter mutation and reservation insert/state change commit or roll back in one Inventory transaction. |
| INV-04 | Only legal conditional transitions mutate reservations. Duplicate/racing commit, release and expiry cannot move quantity twice. COMMITTED, RELEASED and EXPIRED are terminal in MVP. |
| INV-16 | New allocation (None -> HELD) succeeds only if the Inventory-owned sale window is open at PostgreSQL transaction time, checked in the same conditional statement as availability. A booking reserved after close fails with `SALE_WINDOW_CLOSED`, holds nothing and never starts payment. The Booking API check is preliminary and never authorizes allocation. Idempotent retry of a pre-close hold returns that hold. |

For quantity q: reserve moves q from available to held; commit moves q from held to sold; release/expiry moves q from held to available. Payment protection and timestamp passage change no counters.

## Booking, payment and workflow

| ID | Invariant |
|---|---|
| INV-05 | Same booking identity, idempotency key and payload return the original operation, including concurrent retries; a conflicting payload is rejected. Retry cannot create a second logical booking. |
| INV-06 | Payment requests/reconciliation use a stable operation identity/idempotency key and cannot create a second simulated charge. UNKNOWN means lack of definitive knowledge, never a decline. |
| INV-07 | Before payment can have a side effect, its hold is durably protected. Pending/unknown holds are excluded from ordinary expiry. Verified success permits commit; definitive failure permits payment compensation/release. Unresolved outcomes retain inventory and escalate when overdue. |
| INV-08 | CONFIRMED implies verified payment success and durable inventory commit for the booking quantity. FAILED implies no active hold remains and required release completed. EXPIRED implies eligible expiry won before payment protection. A transient error or pending compensation is not a terminal booking result. |
| INV-09 | Saga progress, deadlines, attempts and recovery metadata are durable. Steps/compensations are legal and idempotent; restart resumes the same workflow. Compensation failure stays visible and retryable. |
| INV-10 | No database transaction/lock spans a payment, network, SMTP or broker wait. Module-owned local transactions and durable recovery bridge steps; no global cross-module transaction is assumed. |

## Messaging and downstream effects

| ID | Invariant |
|---|---|
| INV-11 | Business change and its Outbox row share a local transaction. BookingConfirmed is recorded only after verified payment and durable inventory commit; BookingFailed only after finalized failure/compensation. Async intent and its command are durable before 202. Relay marks published only after confirmation. Delivery is at-least-once; duplicates are expected. |
| INV-12 | Subscriber Inbox and durable side effect share a transaction; ACK follows commit. booking.commands distributes work among competing workers. Domain-event Pub/Sub gives independent Ticket Issuance, Notification and Read Model queues their own copies, Inbox scopes and failure isolation. |
| INV-13 | Only BookingConfirmed triggers issuance. With successful recovery, a confirmed booking eventually has exactly booking.quantity ticket rows, one per stable ordinal, protected by unique (booking_id, ticket_ordinal). Tickets, Inbox and TicketIssued Outbox commit together. Issuance failure never reverses confirmation/releases inventory. |
| INV-14 | Notification intake persists deduplicated intents/in-app state before ACK. SMTP acceptance cannot be atomic with marking SENT, so recovery may duplicate email. Notification failure cannot change booking/payment/inventory outcomes. |
| INV-15 | Cache/read projections may be stale; neither Redis, browser nor projection authorizes inventory/payment decisions. Redis outage cannot weaken PostgreSQL correctness. |

Eventual completion assumes dependency recovery and successful retry/DLQ/operator recovery. Unresolved payment/subscriber work remains observable; there is no unconditional completion deadline or exactly-once transport/email guarantee.

## Verification traceability

All IDs below already exist in TODO and the linked phase specifications. This table refines assertions within their existing scopes; it does not implement or complete those tasks. TEST-001 supplies real dependency fixtures. Unit tests alone cannot prove database locking/transactions or broker ACK semantics.

| Invariant | Implementation verification owners | Phase 10 task and required evidence |
|---|---|---|
| INV-01 | INV-001, DB-001 | [TEST-002](../tasks/PHASE-10-automated-verification-load-and-chaos-testing.md#test-002--automate-overselling-idempotency-and-reservation-race-tests): constraints, rollback and 5,000/100 counter assertions |
| INV-02 | INV-001, EXP-001 | TEST-002: reconcile reservation quantities including protected holds; no oversell under races |
| INV-03 | INV-001 | TEST-002: concurrent insufficient-stock allocation and rollback leave no partial counter/reservation change |
| INV-04 | EXP-001, SAGA-002 | TEST-002: duplicate transitions, two expiry workers and expiry-versus-protection/commit race |
| INV-05 | BKG-001 | TEST-002: concurrent same-key/same-payload returns one booking; changed payload conflicts |
| INV-06 | PAY-001, SAGA-002 | [TEST-004](../tasks/PHASE-10-automated-verification-load-and-chaos-testing.md#test-004--run-fault-injection-and-recovery-tests): repeat payment requests and reconcile lost success response to same operation |
| INV-07 | SAGA-002, REC-001, EXP-001 | TEST-004: timeout with actual success/decline, repeated unknown, elapsed hold and overdue alert; restore dependency and reconcile without early release |
| INV-08 | SAGA-001/002 | TEST-004: success/decline recovery, crash between commit and confirmation, failed release then retry; no early terminal result |
| INV-09 | SAGA-001/002, REC-001 | TEST-004: restart mid-step, duplicate result/compensation, unresolved alert and recovery |
| INV-10 | INV-001, OUT-002, SAGA-001, NOTIF-001 | TEST-004: inspect transaction boundaries/locks during dependency stalls, then recover |
| INV-11 | OUT-001/002, QUEUE-001, SAGA-002 | TEST-004: rollback, broker outage, confirm-before-marker crash; accepted work survives and events describe committed outcomes |
| INV-12 | MSG-001, INBOX-001, DLQ-001 | TEST-004: commit-before-ACK crash/redelivery, independent fan-out and paused/poison subscriber isolation |
| INV-13 | TICKET-001 | TEST-004: quantity 3, duplicate confirmation and crash after issuance commit before ACK yield three tickets and one logical TicketIssued effect |
| INV-14 | NOTIF-001 | TEST-004: intent rollback/redelivery, SMTP acceptance-before-SENT crash exposes possible duplicate, retry/failure leaves booking unchanged |
| INV-15 | CACHE-001/002, READ-001, RES-003 | TEST-004: stale projection/Redis outage during booking and subsequent recovery; PostgreSQL invariants still hold |
| INV-16 | INV-001, BKG-001, EVT-001 | TEST-002: booking accepted before close but reserved after close fails `SALE_WINDOW_CLOSED` with no reservation, counter change or payment; allocation racing the boundary; retry of a pre-close hold after close returns the original hold. Set the window relative to PostgreSQL `now()`, not an application clock. |

See the [PRD correctness scenario](../product/PRD.md#correctness-acceptance-scenario). TEST-003/005 provide performance evidence with environment metadata, not a capacity guarantee.
