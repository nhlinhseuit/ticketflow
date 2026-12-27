# Architecture Pattern Coverage — Cloud X Berry Course

This file maps the 27 topics discussed in the course to TicketFlow. It is a coverage plan, not evidence that code has already been implemented. Actual task status remains in root `TODO.md`; a pattern is considered **verified** only when its task contains real test/measurement evidence.

Status meanings: **Planned** = core implementation task exists; **Partial** = documented or partly represented but needs explicit task acceptance/verification; **Optional** = intentionally outside core; **Excluded** = not needed for this product scope.

| # | Course topic | TicketFlow mapping | Task / phase | Status | Evidence expected |
|---:|---|---|---|---|---|
| 1 | Hexagonal Architecture | Inventory reference module demonstrates inbound/outbound ports and adapters; dependency direction tested | BE-001 / INV-001, Phases 1–2 | Planned | Fake outbound adapter unit test; dependency/architecture test |
| 2 | Ports and Adapters | REST and Worker/message consumer are inbound adapters; PostgreSQL is outbound adapter | BE-001 / INV-001 | Planned | Same use case called through two adapters; domain/application independent of EF/ASP.NET |
| 3 | Modular Monolith | API and Worker hosts compose in-process business modules | BE-001, Phase 1 | Planned | Build, host startup, module boundary checks |
| 4 | Microservices | Evidence-based optional extraction of Inventory/Payment | ARCH-EX-001, MS-001, MS-002, Phase 11 | Optional | ADR plus before/after contracts and tests |
| 5 | API Gateway | Single public API host initially; gateway considered after service extraction | PLAN-003, Phase 11 | Optional | ADR explaining why/when a gateway is justified |
| 6 | API Aggregation / BFF | One web client initially; BFF considered only if distinct clients need distinct APIs | PLAN-003, Phase 11 | Optional | Decision record and client needs comparison |
| 7 | Rate Limiting / Token Bucket | Shared Redis Lua Token Bucket for booking admission | RATE-001, Phase 7 | Planned | Multi-instance limit test; 429/refill behavior |
| 8 | Synchronous vs Event-driven | Direct query/command use cases vs durable asynchronous commands/domain events | PLAN-002, PLAN-003, MSG-001 | Planned | Decision matrix and sequence diagrams |
| 9 | Publish/Subscribe | Topic exchange fans BookingConfirmed to three independent queues | MSG-001, TICKET-001, NOTIF-001, READ-001 | Planned | Fan-out test; paused subscriber isolation test |
| 10 | Choosing Call vs Event | Document criteria for request/response vs publishing a business fact | PLAN-002 / PLAN-003 | Planned | ADR/decision matrix with TicketFlow examples |
| 11 | Dual-write Problem | Booking/ticket business changes cannot be committed separately from their outbox records | OUT-001, Phase 3; TICKET-001, Phase 5 | Planned | Commit/rollback tests |
| 12 | Transactional Outbox | Relay publishes committed outbox messages with confirms | OUT-001 / OUT-002 | Planned | Broker outage and crash-window tests |
| 13 | Queue-based Load Leveling | Booking API accepts durable intent and returns 202; command queue buffers bursts | QUEUE-001, Phase 5 | Planned | Broker outage then recovery; queue lag |
| 14 | Competing Consumers | Multiple Booking Command Workers consume the same command queue | QUEUE-002, Phase 5 | Planned | 1/2/4 worker benchmark |
| 15 | Idempotency / Idempotency Keys | Booking API, payment operations, Inbox and ticket uniqueness | BKG-001, PAY-001, INBOX-001, TICKET-001 | Planned | Same key/message repeated; one side effect |
| 16 | Poison Messages / DLQ | Per-queue bounded retries and DLQ | DLQ-001, Phase 5 | Planned | Poison message routed to correct DLQ; safe replay |
| 17 | Timeouts | HTTP dependencies and Saga step deadlines | RES-001, SAGA-001 | Planned | Slow dependency and deadline tests |
| 18 | Retry / Backoff / Jitter | HTTP resilience and message retry policies | RES-001, DLQ-001, NOTIF-001 | Planned | Retry schedule, cap, recovery test |
| 19 | Circuit Breaker | Payment dependency circuit state machine | RES-002 | Planned | CLOSED→OPEN→HALF_OPEN→CLOSED test |
| 20 | Bulkheads | Separate concurrency/resource budgets for read, booking, payment and notification | RES-003 | Planned | Saturate one path; prove another remains available |
| 21 | Graceful Degradation / Fallback | Redis fallback, notification isolation, read stale fallback, dependency failure policies | RES-003, CACHE-002, NOTIF-001 | Planned | Dependency outage and recovery tests |
| 22 | Observability / Correlation IDs / Tracing | OpenTelemetry across API, workers, RabbitMQ and consumers | OBS-001–003 | Planned | Trace continuity, metrics and alert evidence |
| 23 | Cache-Aside | Redis cache for public event/read projections | CACHE-001 | Planned | Hit/miss and DB query comparison |
| 24 | Cache Invalidation / TTL / Stampede | TTL jitter, coalescing, stale fallback | CACHE-002 | Planned | Concurrent expiry test, bounded DB refreshes |
| 25 | Distributed Transactions / Saga | Booking spans inventory and payment without one global DB transaction | SAGA-001 / SAGA-002 | Planned | Success, decline, unknown, compensation, restart |
| 26 | Saga Choreography vs Orchestration | Compare both; implement Orchestration for explicit booking lifecycle | PLAN-003, SAGA-001 | Planned | Sequence comparison and ADR |
| 27 | CQRS / Event Sourcing | CQRS is core; Event Sourcing is a separate optional learning lab | READ-001 / Optional Phase 11 lab | Partial / Optional | Projection tests for CQRS; optional event-store replay lab |

## Deliberate scope decisions

- **Core:** Hexagonal boundaries, Modular Monolith, command vs event communication, Pub/Sub, Outbox/Inbox, Saga Orchestration, CQRS, Cache-Aside, Rate Limiting, resilience and observability.
- **Optional:** API Gateway, BFF, Microservices extraction and Event Sourcing. These are not required to solve the initial General Admission ticket-booking problem.
- **Not required:** real payment gateway, SMS/push, venue scanning platform, Elasticsearch, Kubernetes and production cloud deployment.

## Subscriber coverage

`BookingConfirmed` has three independent subscribers: `ticket-issuance.queue`, `notification.queue` and `readmodel.queue`. `TicketIssued` has two independent subscribers: `notification.queue` and `readmodel.queue`. Each subscriber has its own queue, inbox/deduplication scope, retry/DLQ and metrics. See `MESSAGE_TOPOLOGY.md`.
