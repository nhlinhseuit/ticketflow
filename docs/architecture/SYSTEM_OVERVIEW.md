# TicketFlow System Overview

## Purpose
TicketFlow is a high-concurrency General Admission flash-sale / ticket-booking learning system. Its primary correctness target is that 5,000 concurrent booking attempts against capacity 100 never oversell; this is a test scenario, not a throughput promise.

## Initial deployment model
TicketFlow starts as a **Modular Monolith** with an ASP.NET Core API host and a .NET Worker host. Business modules are in-process and own their data boundaries. Inventory is the reference implementation for **Hexagonal Architecture (Ports & Adapters)**: inbound adapters call application use cases through inbound ports; application/domain code depends on outbound ports; infrastructure adapters implement PostgreSQL and external dependencies. The API and Worker hosts compose the adapters.

Next.js is a separate frontend app in the same repository. Inventory and Payment are not network microservices initially.

## Logical components
- **Next.js Web:** event discovery, booking submission, booking status/history and ticket views.
- **ASP.NET Core API:** validates commands, applies rate limiting/idempotency and serves API reads.
- **Booking module:** booking intent, idempotency, status and Saga ownership.
- **Inventory module:** authoritative capacity, atomic reservation, commit/release/expiry.
- **Payment module:** deterministic payment simulator and status query.
- **Saga module:** persisted booking workflow and compensation.
- **Ticket module:** creates one ticket per purchased quantity after booking confirmation; publishes `TicketIssued`.
- **Notification module:** persists in-app/email notification intents and dispatches email through an SMTP adapter.
- **Read Model module:** CQRS projections for events, bookings and tickets.
- **Worker host:** command consumers, Outbox Relay, Ticket Issuance, Notification intake/dispatch, expiry, reconciliation and projection workers.
- **RabbitMQ:** command work distribution plus domain-event Pub/Sub transport.
- **PostgreSQL:** authoritative business/workflow state, Outbox and Inbox records.
- **Redis:** cache, distributed rate limiting and optional coordination only.
- **Observability:** OpenTelemetry, Prometheus, Grafana and Tempo.

## Messaging paths

### Command work distribution
`BookingRequested` is published through the Outbox to `booking.commands`. Multiple Booking Command Workers may compete for messages from this queue. This is point-to-point work distribution / queue load leveling.

### Domain-event Pub/Sub
Domain facts are published to the `ticketflow.domain-events` topic exchange. Subscribers receive independent copies through separate durable queues:

| Queue | Subscriber | Events | Responsibility |
|---|---|---|---|
| `ticket-issuance.queue` | Ticket Issuance Worker | `BookingConfirmed` | Create ticket records and publish `TicketIssued` through Outbox |
| `notification.queue` | Notification Worker | `BookingConfirmed`, `BookingFailed`, `ReservationExpired`, `TicketIssued` | Persist in-app/email delivery intents and dispatch notifications |
| `readmodel.queue` | Read Projection Worker | `BookingConfirmed`, `BookingFailed`, `ReservationExpired`, `TicketIssued`, relevant event updates | Update query-optimized projections |

A single `BookingConfirmed` is fanned out to all three queues. These subscribers do not compete with each other. Each queue has independent consumer concurrency, Inbox/deduplication, retry and DLQ handling. A stopped Notification consumer must not block Ticket Issuance or Read Model delivery.

`TicketIssued` is published only after ticket records and the ticket module's Outbox record commit. It is independently consumed by Notification and Read Model, not by Ticket Issuance.

## Booking flow (target after Phase 5)
1. Client sends `POST /bookings` with an `Idempotency-Key`.
2. API validates the request and, in one PostgreSQL transaction, inserts booking intent, idempotency result and `BookingRequested` Outbox row.
3. API returns `202 Accepted` with booking ID and `QUEUED` status.
4. Outbox Relay publishes the command to RabbitMQ after broker confirmation.
5. Booking Command Worker deduplicates the command and starts/resumes the persisted Saga.
6. Saga invokes the Inventory application use case; Inventory atomically reserves quantity and persists reservation + Outbox event.
7. Saga invokes Payment using a stable payment idempotency key.
8. Definitive success leads to inventory commit and booking confirmation; definitive failure leads to idempotent release/compensation.
9. Timeout/ambiguous payment becomes `PAYMENT_UNKNOWN`; reservation remains protected while reconciliation queries actual payment state.
10. `BookingConfirmed` is persisted to Outbox and published to the domain-event exchange. Ticket Issuance, Notification and Read Model receive independent copies.
11. Ticket Issuance persists ticket records + Inbox + `TicketIssued` Outbox atomically.
12. Notification persists delivery intents/in-app notifications and dispatches email; Read Model updates projections.

## Intermediate architecture by phase
- **Before Phase 5:** booking can run through the initial direct/synchronous application flow; messaging components are introduced incrementally for reliable events and persisted Saga steps.
- **Phase 5 onward:** booking acceptance becomes asynchronous and returns `202 Accepted`; the command queue starts/resumes the Saga.
- The target topology in this document describes the intended system after Phase 5/6, not a requirement to implement every queue in Phase 1.

## Reservation expiry flow
- Worker polls bounded batches of eligible `HELD` reservations whose `expires_at <= now`.
- Claim/lock and conditional transition prevent two workers from releasing the same reservation.
- Reservation state change, inventory counter release and Outbox event are one transaction within Inventory ownership.
- `PAYMENT_PENDING` and `PAYMENT_UNKNOWN` are not released by the ordinary expiry path.

## Notification delivery semantics
- Notification intake persists Inbox marker and delivery intent before ACK.
- Email dispatch occurs outside the booking transaction and has bounded retry.
- SMTP/provider acceptance followed by a process crash before marking `SENT` can produce a duplicate email. The system does not claim exactly-once email delivery.
- Notification failure never reverses confirmed booking or inventory state.

## Data authority
- PostgreSQL: authoritative state and invariants.
- Redis: disposable cache/coordination.
- RabbitMQ: transport; messages can be redelivered.
- Read Model: eventual-consistent query projection.
- Mailpit: local SMTP sink only; not a production mail provider.

## Architecture evolution
Only after tests and benchmark evidence may Inventory or Payment be extracted into separate deployable services with independent data ownership and explicit network contracts.
