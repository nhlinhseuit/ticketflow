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
- **Booking Saga:** persisted workflow and compensation owned by Bookings; not a separate network service or an additional data owner.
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
4. Outbox Relay publishes the command to RabbitMQ outside the business transaction and marks it published only after broker confirmation.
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

## Diagram source and reading order (PLAN-002)

The editable Mermaid sources below describe the target after Phases 5/6 using the **initial modular-monolith deployment model**. They are design artifacts, not evidence that the application exists. Earlier direct flow remains as described above. Context/container views use ordinary Mermaid flowcharts with C4-style levels and explicit boundaries; no extra diagram framework is required.

| View | Source | What to inspect |
|---|---|---|
| System context | [01-system-context.mmd](diagrams/01-system-context.mmd) | Attendee/operator, product boundary and local email sink |
| Containers | [02-containers.mmd](diagrams/02-containers.mmd) | Next.js, API and Worker hosts, PostgreSQL, RabbitMQ, Redis, Mailpit and observability |
| Inventory component / dependency view | [03-inventory-hexagon.mmd](diagrams/03-inventory-hexagon.mmd) | REST/worker inbound adapters, application ports/use cases, pure domain and PostgreSQL/clock outbound adapters |
| Durable acceptance and transport | [04-booking-acceptance.mmd](diagrams/04-booking-acceptance.mmd) | Local acceptance transaction, 202, relay confirms, command deduplication and ACK |
| Booking Saga | [05-booking-saga.mmd](diagrams/05-booking-saga.mmd) | Reserve, protect, payment, unknown reconciliation, commit/confirmation and release/compensation |
| Expiry race | [06-reservation-expiry.mmd](diagrams/06-reservation-expiry.mmd) | Conditional expiry, payment protection, counter transaction and booking recovery |
| Domain-event fan-out | [07-domain-event-fanout.mmd](diagrams/07-domain-event-fanout.mmd) | Three independent subscriber queues, TicketIssued Outbox and external SMTP crash window |

## Invocation and consistency boundaries

- Browser/Web to API is HTTP. Browser requests and displayed availability are untrusted inputs; backend use cases validate and decide. Next.js server-rendered reads can also use the API; this view adds no BFF or second business authority.
- Within API/Worker hosts, application calls to Inventory, Payments and Bookings are **in-process calls through owned application contracts**. In particular, the simulator is an in-process Payment module with its own persistence; lost responses/timeouts are simulated observations, not a new remote payment service. Saga recovery remains necessary even without networked microservices because processes and individually committed steps can fail.
- API and Worker hosts do not share process memory. Booking handoff uses durable PostgreSQL intent/Outbox and RabbitMQ; expiry and reconciliation scan durable state through owned application operations. No direct API-to-Worker RPC is introduced.
- PostgreSQL connections, RabbitMQ delivery, Redis and SMTP cross infrastructure/network boundaries. Each module accesses its own tables through its adapters. One shared PostgreSQL instance is not permission for cross-module table access or one global transaction.
- Inventory counters, reservation state and the corresponding Inventory Outbox row form one local atomic change. Booking finalization and its Booking Outbox row form another. Cross-module observations can lag between Saga steps; do not publish confirmation before the durable Inventory commit result is verified.
- Command Inbox intake must durably start/resume recoverable Saga work before ACK. ACK does not mean the entire Saga/payment is complete. Crash after intake commit is safe only because the pending Saga step remains recoverable without retaining the broker delivery. A retry sees the original Inbox/workflow.
- In the hexagonal view, solid arrows from adapters show invocation and from application to ports/domain show dependency. Dotted implementation arrows point from infrastructure to application-owned interfaces. Hosts inject adapters at runtime. Domain does not depend on EF, ASP.NET, RabbitMQ or Infrastructure. SQL operations inside the local persistence transaction are expected; payment/module/broker waits are outside it.
- Solid broker arrows represent asynchronous delivery, never synchronous module invocation. Each subscriber has an independent Inbox transaction and ACK. Telemetry arrows carry diagnostic data and cannot authorize booking decisions. Observability is completed incrementally through OBS-001/002/003; no collector/exporter implementation is chosen here.

## Message ownership and routing review

These are the already named messages from [MESSAGE_TOPOLOGY](MESSAGE_TOPOLOGY.md), not frozen schemas. PLAN-003/MSG-001 owns envelope/routing contracts. Direct reserve/protect/payment/status/commit/release results in the sequences are application return values, not new broker events.

| Message / durable fact | Business producer and persistence | Transport and consumer(s) |
|---|---|---|
| BookingRequested command | Booking acceptance: intent + idempotency result + command Outbox | Relay -> command exchange -> booking.commands -> competing Booking Command Workers; durable Saga intake before ACK |
| BookingConfirmed | Bookings/Saga: verified payment + durable Inventory commit result, then confirmed booking + Outbox | Relay -> domain-event topic exchange -> Ticket Issuance, Notification and Read Model, each through its own queue |
| BookingFailed | Bookings/Saga: definitive rejection with no hold or completed compensation, then failed booking + Outbox | Relay -> domain-event topic exchange -> Notification and Read Model |
| ReservationExpired | Inventory: eligible expiry + counter return + Outbox in one transaction | Relay -> domain-event topic exchange -> Notification and Read Model. Saga independently resumes through Inventory application result/status to finalize booking EXPIRED; no extra Saga event subscription is added |
| TicketIssued | Tickets: ticket rows + subscriber Inbox + Outbox in one transaction | Relay -> domain-event topic exchange -> Notification and Read Model; never Ticket Issuance |
| Event update events (names not frozen here) | Events module after an approved event change | Domain-event exchange -> Read Model via readmodel.queue; exact event contracts remain with PLAN-003/MSG-001/READ-001 |

Publisher confirms are broker responses to the relay. ACK is a consumer response to its broker delivery after durable commit. Neither is a domain fact. Status lookup is an owned application query. Delivery intent is Notification-owned database work consumed by its dispatcher; it is not a new shared RabbitMQ queue.

## Failure ownership and recovery review

The table covers the branches and crash windows in the diagrams, including infrastructure failures shared by multiple steps. Transient retries are bounded/scheduled; exhausted budgets become visible for recovery, not silent abandonment. Durable commands/events and consumer work follow the existing retry/DLQ rules.

| Failure / window | Owner and durable state | Recovery path / existing verification tasks |
|---|---|---|
| Validation, conflicting key or admission rejection before acceptance | API/Bookings; no newly accepted operation | Return appropriate error; same-payload retry retrieves original operation; contracts remain PLAN-003. BKG-001, RATE-001 |
| Acceptance database transaction fails | Bookings; intent/idempotency/command roll back together | Client retries same key after recovery. BKG-001, OUT-001 |
| Acceptance commits but HTTP response is lost | Bookings; original intent/key/Outbox retained | Same key returns original booking, never a second intent. BKG-001, QUEUE-001 |
| Broker unavailable or publisher confirmation missing | Relay; Outbox remains unpublished/eligible | Retry after recovery, alert lag; duplicate publish is safe. OUT-002, TEST-004 |
| Broker confirms but relay crashes before published marker | Relay; durable broker message and unmarked Outbox | Republish same message identity; subscriber Inbox absorbs duplicates. OUT-002, INBOX-001 |
| Command delivery before/after Saga intake commit, before ACK | Command worker; Inbox and recoverable Saga intake are atomic | Before commit: rollback and broker redelivery; after commit: ACK/redelivery deduplication, persisted Saga resumes. INBOX-001, SAGA-001 |
| Inventory insufficient, sale window closed at reservation time, or reserve transaction fails | Inventory; no partial allocation | Definitive insufficient-stock or `SALE_WINDOW_CLOSED` result finalizes FAILED with no hold and no payment; DB/transient error keeps Saga retryable using same reservation identity. INV-001, SAGA-001 |
| Expiry wins before payment protection | Inventory; EXPIRED and counter return committed together | Do not invoke payment; Saga reads owned durable result and finalizes EXPIRED. A due hold still HELD awaits a committed expiry result and remains nonterminal; timestamp alone is not an EXPIRED result. EXP-001, SAGA-002 |
| Protection/step persistence fails or worker crashes before payment | Inventory/Bookings own their local results; existing HELD or protected hold remains authoritative | Resume conditional protection and same payment identity; if expired, do not pay; protected PAYMENT_PENDING cannot be blindly expired. SAGA-001/002, REC-001 |
| Payment timeout, missing response or unresolved status, including crash before UNKNOWN persistence | Saga/Payments; simulator result durable, hold already protected in PAYMENT_PENDING or PAYMENT_UNKNOWN | Query/resume same key outside transactions; verified success commits, verified decline releases; pending stays protected; overdue unknown alerts/manual review without synthetic failure. PAY-001, SAGA-002, REC-001 |
| Commit/release call fails or worker crashes after Inventory commit before booking finalization | Saga and Inventory; durable step/result identified by same reservation | Read/retry same operation; keep compensation nonterminal until release; committed inventory never released. Finalize booking + event once conditions hold. SAGA-001/002 |
| Multiple expiry workers, DB rollback or protected hold in expiry scan | Inventory; one conditional transition or no change | Bounded retry after rollback; duplicates/losing workers skip; normal expiry excludes protected states. EXP-001, TEST-002 |
| Subscriber transaction fails or commits before process crash/ACK | Each subscriber separately; its Inbox and effects roll back/commit together | Redelivery and Inbox deduplication; ticket uniqueness protects ordinals. INBOX-001, TICKET-001, READ-001, NOTIF-001 |
| Notification paused, issuance fails or poison message exhausts retries | Affected subscriber owns backlog/retry/DLQ; other queues continue | Fix cause and replay idempotently; no reversal of confirmed booking; alert backlog. DLQ-001, TICKET-001, NOTIF-001 |
| SMTP unavailable, permanent rejection, or acceptance before dispatcher crash/SENT | Notification dispatcher; durable intent and claim/retry status | Recover stale claim, bounded retries or visible FAILED/manual replay. Acceptance-before-SENT can duplicate email; never undo booking. NOTIF-001 |
| Redis stale/unavailable or projection delayed | ReadModel/cache/admission-control owners; PostgreSQL remains authoritative | Documented bounded read fallback/admission policy in CACHE/RES/RATE tasks; no cache-based allocation. CACHE-001/002, RES-003, RATE-001 |

## Required walkthroughs

**Payment timeout:** In diagram 05, Inventory commits HELD -> PAYMENT_PENDING before the simulator can run. If its response is lost, the quantity still belongs to held inventory. UNKNOWN persistence and reconciliation do not change counters. Ordinary expiry in diagram 06 excludes both protected states. Only verified success moves held -> sold; only verified decline moves held -> available. If no outcome can be obtained by the deadline, recovery alerts and retains the hold. Crash before recording UNKNOWN is still safe because PAYMENT_PENDING was already durable.

**RabbitMQ outage:** In diagram 04, the API returns 202 only after intent/key/BookingRequested Outbox commit. The relay closes its claim transaction before attempting publish. A broker outage leaves the Outbox unmarked; the booking remains QUEUED. After recovery the relay publishes and marks only after confirmation. Crash between confirm and marker may duplicate delivery, so command intake deduplicates and durably starts/resumes the Saga before ACK. Database failure before acceptance cannot produce a valid 202.

## Optional extraction target — separate from the initial deployment

The possible future Inventory/Payment extraction belongs to ARCH-EX-001 and MS-001/MS-002. It requires measured ownership/bottleneck evidence, a human-approved ADR and preservation of the same invariants. Only then would selected in-process ports become network contracts and data ownership become independently deployed. That would introduce additional timeout/contract/recovery concerns; the present diagrams deliberately keep those modules inside the two-host modular monolith. No service extraction, gateway, BFF or additional infrastructure is approved by PLAN-002.
