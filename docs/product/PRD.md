# Product Requirements — TicketFlow

## Product statement
TicketFlow is a small General Admission ticket-booking platform designed as a System Design learning project. It exposes the difficult parts of a flash-sale workflow: limited inventory, concurrent booking, temporary reservation, ambiguous payment result, reliable event delivery and operational visibility.

## Actors
- **Attendee:** browses events, requests tickets, follows booking status and views history.
- **Operator/Admin (minimal):** creates events, configures ticket capacity and inspects system/failed workflows for local demo purposes.
- **System workers:** process booking commands, expiry, reconciliation, projections and notifications.

## In-scope user journeys
1. Browse paginated events and event detail.
2. Submit a booking for a quantity of General Admission tickets.
3. Receive a durable booking ID and `202 Accepted` while asynchronous processing continues.
4. Inventory is reserved only if enough capacity remains.
5. Simulated payment may succeed, definitively fail, be delayed or return an unknown outcome.
6. Booking is confirmed only after payment is verified and inventory is committed.
7. Failed payment releases inventory through an idempotent compensation.
8. User can inspect booking status/history.
9. Expired eligible reservations are released by a background worker.
10. Each confirmed booking produces one digital ticket record per purchased ticket, with a unique ticket identifier and QR payload for the demo.
11. Attendees receive booking/ticket updates through in-app notifications and local-development email delivery.

## Out of scope for MVP
Seat maps/assigned seats, real payment processing, refunds, coupons, loyalty, multi-vendor marketplace, recommendation engine, SMS/push, venue gate-scanning application, mobile app, Kubernetes and production cloud deployment.

## Functional requirements
- Event create/list/detail with bounded pagination.
- Event has finite General Admission capacity and sale window.
- Booking request accepts event, user/session identity, quantity and idempotency key.
- Booking API returns 202 only after booking intent and outbox command are durable.
- Inventory reservation is atomic and rejects insufficient capacity.
- Reservation has expiry timestamp and legal state transitions.
- Payment simulator is deterministic/configurable in tests.
- Saga orchestrates inventory/payment/confirmation and compensation.
- Unknown payment is reconciled before release.
- Read endpoints expose booking status/history, event information and issued-ticket summaries.
- `BookingConfirmed` is independently delivered to Ticket Issuance, Notification and Read Model subscribers.
- Ticket Issuance creates exactly one ticket per confirmed booking quantity and publishes `TicketIssued` through its Outbox.
- Notification supports email (Mailpit locally) and in-app delivery intents with persisted status/retry.
- Notification or ticket-delivery failure cannot reverse a confirmed booking or release inventory.

## Non-functional requirements
- **Correctness:** never oversell; all inventory counters non-negative and reconcile to total.
- **Durability:** accepted commands/events survive application or broker interruption after DB commit.
- **Idempotency:** API retries, payment retries and message redelivery do not duplicate side effects.
- **Resilience:** bounded timeouts/retries, Circuit Breaker, Bulkhead and documented degradation.
- **Performance:** benchmark under increasing concurrency; report p50/p95/p99, throughput, queue lag and database metrics.
- **Observability:** logs, metrics, traces, dashboards and actionable alert/runbook for critical failures.
- **Security:** no real payment credentials; no secrets or sensitive payment data in logs.

## Core business rules
- General Admission only; user requests a quantity, not seat identifiers.
- PostgreSQL decides whether reservation succeeds.
- Public availability is informational and may be stale.
- Reservation expiry is evaluated against persisted UTC `expires_at` and status.
- New inventory is allocated only while the sale window is open at PostgreSQL time inside the reservation transaction; the Booking API check is preliminary only.
- `PAYMENT_PENDING`/`PAYMENT_UNKNOWN` are not automatically released by ordinary expiry processing.
- Confirmed payment must not be represented as failed due to transport timeout.

## Baseline assumptions and clarified boundaries

- A booking requests a positive integer quantity for one event and one user/session identity. Backend validation rejects invalid quantities and enforces the event sale window (see [Sale window rule](#sale-window-rule)). Exact boundary responses, key scoping and retention belong to PLAN-003/BKG-001.
- Same identity, idempotency key and payload return the original operation, including concurrent retries; a changed payload conflicts.
- `202 Accepted` means durable intent, not a hold, payment success or a ticket. This is the target after QUEUE-001; earlier phases may use the direct application flow documented in SYSTEM_OVERVIEW.
- Active holds include `HELD`, `PAYMENT_PENDING` and `PAYMENT_UNKNOWN`, even after the original expiry timestamp. Passage of time alone changes no inventory counters. See [invariants](../architecture/INVARIANTS.md) and [state transitions](../architecture/STATE_MACHINES.md).
- Before payment can start, Inventory must durably protect the hold from ordinary expiry. Timeout, lost response, an open circuit or exhausted retries do not authorize release. Reconciliation queries the same payment operation; verified success commits the hold and definitive decline releases it.
- Unresolved payments retain their holds and raise an alert/manual-review case when overdue. Hold duration, reconciliation schedule and alert deadline are configuration owned by EXP-001/REC-001, tested with a controlled clock. No elapsed-time rule may turn an unknown result into failure. This trades temporary availability for payment/inventory safety.
- Payment uses the simulator; no card collection or real charge is required. Delay is a test behavior, not a terminal state. Workflow knowledge may be UNKNOWN while the simulator has already persisted success.
- `CONFIRMED` requires verified payment and durable inventory commit; tickets and notifications may still be pending. Downstream failure never reverses confirmation.
- Notification intents are deduplicated. SMTP acceptance and recording SENT cannot be atomic; a crash between them may produce duplicate email. External delivery is not exactly once.
- PostgreSQL owns inventory, bookings, simulator outcomes and Saga state. Redis, browser state and projections never authorize business decisions. Owned local module transactions and recoverable Saga steps bridge changes; no global transaction is assumed.
- Operator setup/inspection is for the local demo. PLAN-001 adds neither a production identity system nor a post-sale capacity-editing feature. Production authorization and capacity mutation policy need separate decisions if requested.

## Sale window rule

Decided by the Product Owner on 2026-12-27.

- The sale window is the half-open interval `[sale_starts_at, sale_ends_at)` in UTC. A ticket can be newly reserved only while the window is open **at the moment Inventory allocates it**.
- The window is checked in two places, and they serve different purposes:

| When | Check | Purpose | Authoritative? |
|---|---|---|---|
| Booking API receives the request | Preliminary check against the Events read path | Fail fast: a request for a closed event gets a synchronous error and no booking intent, Outbox command or 202 | No |
| Inventory reservation executes | The same conditional statement that decrements availability, evaluated with PostgreSQL transaction time | Guarantee the window is still open when the ticket is actually held | **Yes** |

- Queue delay is the reason the API check is not enough. Example: window 10:00–11:00, request at 10:59:50 gets `202 Accepted`, worker reserves at 11:00:05. Result: booking `FAILED` with reason `SALE_WINDOW_CLOSED`; no inventory is reserved and Payment is never started. 202 only ever meant durable intent.
- The authoritative check, the availability condition and the counter mutation are one atomic statement in one Inventory transaction, so the window cannot close between "check passed" and "inventory updated". PostgreSQL time is used instead of the application-server clock so every worker judges the boundary by the same clock.
- Module ownership: Events owns the sale window definition. Inventory keeps its own copy of `sale_starts_at`/`sale_ends_at` on its inventory row, written when the event's inventory is created at publish (EVT-001). Inventory never reads Events tables. Changing a published sale window is out of MVP scope, like post-sale capacity editing. Adding it later requires updating Inventory's copy through an Inventory application port, serialized on the same row.
- The window gates **new allocation only**. A retry of a reservation that already succeeded before close returns the original hold, even after close. Holds acquired before close continue normally through payment, commit, release or expiry after close. Inventory released or expired after close is not resold.
- The window is not re-checked at payment, commit or confirmation. A buyer who held a ticket in time is not penalized because payment finished after close.

## Non-functional verification mapping

These are future verification obligations, not claims that tests have already passed.

| Requirement above | Verification approach | Existing task owners |
|---|---|---|
| Correctness | Real PostgreSQL constraints, rollback, concurrency and expiry races; reconcile counter/reservation quantities | INV-001, EXP-001, TEST-002 |
| Durability | Crash at commit/publish/ACK boundaries; stop and restore broker; inspect accepted work and recovery | OUT-001/002, INBOX-001, QUEUE-001, TEST-004 |
| Idempotency | Concurrent same-key requests, changed-payload conflict, repeated payment calls and duplicate subscriber delivery; account for SMTP exception | BKG-001, PAY-001, TICKET-001, NOTIF-001, TEST-002/004 |
| Resilience | Inject slow/unavailable dependencies, exhaust bounded budgets, restore service and verify recovery/isolation | RES-001/002/003, DLQ-001, TEST-004 |
| Performance | Progressive load profiles recording p50/p95/p99, throughput, errors, queue lag, lock waits and pool saturation with environment metadata | TEST-003/005 |
| Observability | Follow correlation across API/workers/subscribers; trigger stuck-payment/backlog alerts and exercise runbooks | REC-001, OBS-001/002/003, TEST-004 |
| Security | Review configuration/examples for secrets and inspect logs/traces during simulated payment failures; no production security assurance claimed | BE-001 configuration review, OBS-001 telemetry review |

## Correctness acceptance scenario

Start an event with `total_quantity = available_quantity = 100` and `held_quantity = sold_quantity = 0`. Submit 5,000 concurrent distinct booking attempts requesting one ticket each. At every committed inventory transition, counters must remain non-negative, sum to 100, and sold plus active held must not exceed 100. Coherent PostgreSQL snapshots must reconcile counters to reservation quantities; HTTP success counts alone are insufficient.

With no expiry/payment failures and eventual successful processing, at most 100 attempts acquire inventory and final sold quantity is 100. With failure/expiry, returned inventory may be reserved again: cumulative successful holds may exceed 100 while simultaneous holds plus sold never can. Duplicate-key requests are separate idempotency cases.

TEST-002 owns correctness evidence; TEST-003/005 own measured load profiles. A smaller CI profile does not prove the full scenario. Record machine/runtime/database settings and load-generator limits. The 5,000-attempt/100-ticket scenario is a correctness test target, not a 5,000-VU capacity promise or latency SLO.
