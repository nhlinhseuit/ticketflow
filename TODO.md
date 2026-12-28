# TicketFlow — Master TODO

> **Single source of truth for task status.** Task purpose, scope, acceptance criteria and verification live in the linked phase file. Never maintain a second status tracker.

## Status legend
- `[ ]` **NOT STARTED**
- `[~]` **IN PROGRESS**
- `[!]` **BLOCKED** — include exact blocker in task record
- `[x]` **DONE** — acceptance criteria and verification evidence passed
- `[-]` **DEFERRED** — optional task deliberately not selected

**Rule:** Code written is not the same as task completed. A task is `[x]` only after the tests/checks ran and actual evidence is recorded in its phase file. Codex must update this file after every task, including one row in the Change log with the actual status change and verification summary.

## Current focus
- **Recommended first task:** `PLAN-001` — Product requirements, business rules & invariants.
- Only one task should be active at a time unless the human explicitly approves independent parallel work.

## A. Product & architecture planning

- [x] **[PLAN-001](docs/tasks/PHASE-00-product-and-architecture-baseline.md)** — Product requirements, business rules & invariants *(Phase 0; Planning)*
- [x] **[PLAN-002](docs/tasks/PHASE-00-product-and-architecture-baseline.md)** — System context, containers & critical sequence diagrams *(Phase 0; Planning)* — depends: PLAN-001
- [ ] **[PLAN-003](docs/tasks/PHASE-00-product-and-architecture-baseline.md)** — API contracts, event envelope & architecture decision records *(Phase 0; Planning)* — depends: PLAN-001, PLAN-002

## B. Repository & developer experience

- [ ] **[REPO-001](docs/tasks/PHASE-01-monorepo-and-developer-foundation.md)** — Initialize root monorepo structure and repository scripts *(Phase 1; DevEx)* — depends: PLAN-001
- [ ] **[DEV-001](docs/tasks/PHASE-01-monorepo-and-developer-foundation.md)** — Add formatting, build/test scripts and CI quality gates *(Phase 1; DevEx)* — depends: BE-001, FE-001

## C. Backend – .NET platform & core domain

- [ ] **[BE-001](docs/tasks/PHASE-01-monorepo-and-developer-foundation.md)** — Create .NET 10 solution, API host, Worker host and module boundaries *(Phase 1; Backend)* — depends: REPO-001, PLAN-003
- [ ] **[DB-001](docs/tasks/PHASE-02-core-domain-booking-and-inventory-correctness.md)** — Create database schemas, EF Core migrations and persistence baseline *(Phase 2; Backend)* — depends: BE-001, INFRA-001
- [ ] **[EVT-001](docs/tasks/PHASE-02-core-domain-booking-and-inventory-correctness.md)** — Implement event creation and public event query APIs *(Phase 2; Backend)* — depends: DB-001, BE-001
- [ ] **[INV-001](docs/tasks/PHASE-02-core-domain-booking-and-inventory-correctness.md)** — Implement atomic inventory reservation and overselling protection *(Phase 2; Backend)* — depends: DB-001
- [ ] **[BKG-001](docs/tasks/PHASE-02-core-domain-booking-and-inventory-correctness.md)** — Implement booking request lifecycle and API idempotency *(Phase 2; Backend)* — depends: EVT-001, INV-001
- [ ] **[EXP-001](docs/tasks/PHASE-02-core-domain-booking-and-inventory-correctness.md)** — Implement Reservation Expiry Worker with race-safe state transition *(Phase 2; Backend)* — depends: INV-001, DB-001

## D. Backend – messaging, workflow & workers

- [ ] **[MSG-001](docs/tasks/PHASE-03-reliable-messaging-outbox-inbox-and-rabbitmq.md)** — Define versioned message envelope and RabbitMQ topology *(Phase 3; Backend/Infra)* — depends: PLAN-003, INFRA-001
- [ ] **[OUT-001](docs/tasks/PHASE-03-reliable-messaging-outbox-inbox-and-rabbitmq.md)** — Implement reusable transactional Outbox persistence for module transactions *(Phase 3; Backend)* — depends: MSG-001, DB-001, BKG-001
- [ ] **[OUT-002](docs/tasks/PHASE-03-reliable-messaging-outbox-inbox-and-rabbitmq.md)** — Implement Outbox Relay with publisher confirms and bounded retry *(Phase 3; Backend)* — depends: OUT-001, MSG-001, INFRA-001
- [ ] **[INBOX-001](docs/tasks/PHASE-03-reliable-messaging-outbox-inbox-and-rabbitmq.md)** — Implement idempotent consumer Inbox/deduplication *(Phase 3; Backend)* — depends: OUT-002, MSG-001
- [ ] **[PAY-001](docs/tasks/PHASE-04-payment-simulation-and-saga-orchestration.md)** — Implement deterministic Payment Simulator with idempotent operations *(Phase 4; Backend)* — depends: DB-001, BKG-001
- [ ] **[SAGA-001](docs/tasks/PHASE-04-payment-simulation-and-saga-orchestration.md)** — Implement persisted Booking Saga Orchestrator state machine *(Phase 4; Backend)* — depends: PAY-001, INV-001, OUT-001, INBOX-001
- [ ] **[SAGA-002](docs/tasks/PHASE-04-payment-simulation-and-saga-orchestration.md)** — Implement Saga compensation and PAYMENT_UNKNOWN safety path *(Phase 4; Backend)* — depends: SAGA-001, PAY-001, EXP-001
- [ ] **[REC-001](docs/tasks/PHASE-04-payment-simulation-and-saga-orchestration.md)** — Implement Saga timeout detection, payment reconciliation and stuck-work alerts *(Phase 4; Backend/Observability)* — depends: SAGA-002
- [ ] **[QUEUE-001](docs/tasks/PHASE-05-queue-load-leveling-consumers-and-dlq.md)** — Make booking acceptance asynchronous through Outbox-backed command queue *(Phase 5; Backend)* — depends: BKG-001, OUT-002, SAGA-001
- [ ] **[QUEUE-002](docs/tasks/PHASE-05-queue-load-leveling-consumers-and-dlq.md)** — Scale competing consumers and configure RabbitMQ prefetch/backpressure *(Phase 5; Backend/Infrastructure)* — depends: QUEUE-001, INBOX-001
- [ ] **[TICKET-001](docs/tasks/PHASE-05-queue-load-leveling-consumers-and-dlq.md)** — Implement Ticket Issuance subscriber, ticket records/QR payloads and TicketIssued Outbox event *(Phase 5; Backend/Messaging)* — depends: SAGA-002, MSG-001, OUT-002, INBOX-001
- [ ] **[NOTIF-001](docs/tasks/PHASE-05-queue-load-leveling-consumers-and-dlq.md)** — Implement Notification subscriber with email and in-app delivery *(Phase 5; Backend/Messaging)* — depends: TICKET-001, MSG-001, INBOX-001
- [ ] **[DLQ-001](docs/tasks/PHASE-05-queue-load-leveling-consumers-and-dlq.md)** — Implement bounded retry, delayed retry and Dead Letter Queue handling *(Phase 5; Backend/Infrastructure)* — depends: QUEUE-002, TICKET-001, NOTIF-001, MSG-001

## E. Backend – read model, cache & resilience

- [ ] **[READ-001](docs/tasks/PHASE-06-cqrs-read-model-and-redis-caching.md)** — Implement CQRS read projections from domain events *(Phase 6; Backend)* — depends: MSG-001, INBOX-001, BKG-001, EVT-001, TICKET-001
- [ ] **[CACHE-001](docs/tasks/PHASE-06-cqrs-read-model-and-redis-caching.md)** — Implement Redis Cache-Aside for public event reads *(Phase 6; Backend)* — depends: READ-001, INFRA-001
- [ ] **[CACHE-002](docs/tasks/PHASE-06-cqrs-read-model-and-redis-caching.md)** — Protect cache from stampede with TTL jitter, coalescing and stale fallback *(Phase 6; Backend)* — depends: CACHE-001
- [ ] **[RATE-001](docs/tasks/PHASE-07-rate-limiting-and-resilience.md)** — Implement distributed Token Bucket rate limiter with Redis Lua *(Phase 7; Backend)* — depends: INFRA-001, BE-001
- [ ] **[RES-001](docs/tasks/PHASE-07-rate-limiting-and-resilience.md)** — Add explicit timeouts and bounded retry with exponential backoff/jitter *(Phase 7; Backend)* — depends: PAY-001, DLQ-001
- [ ] **[RES-002](docs/tasks/PHASE-07-rate-limiting-and-resilience.md)** — Add Circuit Breaker to payment dependency *(Phase 7; Backend)* — depends: RES-001, PAY-001
- [ ] **[RES-003](docs/tasks/PHASE-07-rate-limiting-and-resilience.md)** — Implement Bulkhead and Graceful Degradation policies *(Phase 7; Backend)* — depends: CACHE-002, RES-001

## F. Frontend / UI

- [ ] **[FE-001](docs/tasks/PHASE-01-monorepo-and-developer-foundation.md)** — Create Next.js frontend shell and typed API client boundary *(Phase 1; UI)* — depends: REPO-001, PLAN-003
- [ ] **[UI-001](docs/tasks/PHASE-08-frontend-booking-experience.md)** — Build event listing and event detail UI *(Phase 8; UI)* — depends: FE-001, EVT-001
- [ ] **[UI-002](docs/tasks/PHASE-08-frontend-booking-experience.md)** — Build booking submission and asynchronous booking-status UX *(Phase 8; UI)* — depends: UI-001, QUEUE-001, BKG-001
- [ ] **[UI-003](docs/tasks/PHASE-08-frontend-booking-experience.md)** — Build booking history and resilient user-facing states *(Phase 8; UI)* — depends: UI-002, BKG-001, TICKET-001, READ-001

## G. Infrastructure & observability

- [ ] **[INFRA-001](docs/tasks/PHASE-01-monorepo-and-developer-foundation.md)** — Add local PostgreSQL, RabbitMQ and Redis with Docker Compose *(Phase 1; Infrastructure)* — depends: REPO-001, PLAN-003
- [ ] **[OBS-001](docs/tasks/PHASE-09-observability-and-monitoring-dashboard.md)** — Instrument API, workers and messaging with OpenTelemetry *(Phase 9; Observability)* — depends: BE-001, MSG-001
- [ ] **[OBS-002](docs/tasks/PHASE-09-observability-and-monitoring-dashboard.md)** — Build Grafana dashboards for system, booking, Saga, messaging and database *(Phase 9; Observability)* — depends: OBS-001, INFRA-001
- [ ] **[OBS-003](docs/tasks/PHASE-09-observability-and-monitoring-dashboard.md)** — Add alert rules and operational runbooks *(Phase 9; Observability)* — depends: OBS-002, REC-001

## H. Testing, performance & chaos

- [ ] **[TEST-001](docs/tasks/PHASE-10-automated-verification-load-and-chaos-testing.md)** — Build integration test infrastructure with Testcontainers *(Phase 10; Testing)* — depends: BE-001, INFRA-001
- [ ] **[TEST-002](docs/tasks/PHASE-10-automated-verification-load-and-chaos-testing.md)** — Automate overselling, idempotency and reservation race tests *(Phase 10; Testing)* — depends: INV-001, BKG-001, EXP-001, TEST-001
- [ ] **[TEST-003](docs/tasks/PHASE-10-automated-verification-load-and-chaos-testing.md)** — Create k6 baseline, stress, spike, soak and worker-scaling suites *(Phase 10; Testing)* — depends: QUEUE-002, OBS-002, TEST-001
- [ ] **[TEST-004](docs/tasks/PHASE-10-automated-verification-load-and-chaos-testing.md)** — Run fault-injection and recovery tests *(Phase 10; Testing)* — depends: OUT-002, SAGA-002, DLQ-001, RES-003, OBS-003
- [ ] **[TEST-005](docs/tasks/PHASE-10-automated-verification-load-and-chaos-testing.md)** — Publish benchmark report and inventory contention comparison *(Phase 10; Testing)* — depends: INV-001, TEST-002, TEST-003, OBS-002

## I. Optional – architecture evolution

- [-] **[ARCH-EX-001](docs/tasks/PHASE-11-optional-architecture-evolution-to-microservices.md)** — Write service-extraction ADR based on measured ownership and bottlenecks *(Phase 11; Architecture)* — depends: TEST-005
- [-] **[MS-001](docs/tasks/PHASE-11-optional-architecture-evolution-to-microservices.md)** — Extract Inventory into an independently deployable service (optional) *(Phase 11; Backend/Architecture)* — depends: ARCH-EX-001
- [-] **[MS-002](docs/tasks/PHASE-11-optional-architecture-evolution-to-microservices.md)** — Extract Payment into an independently deployable service (optional) *(Phase 11; Backend/Architecture)* — depends: ARCH-EX-001, PAY-001, SAGA-002

Core backlog: 44 tasks. Optional architecture-evolution backlog: 3 tasks.

## Change log

| Date | Task ID | Status change | Verification summary |
|---|---|---|---|
| — | — | Initial backlog created | Planning scaffold only; no application task has been implemented. |
| 2026-12-27 | PLAN-001 | NOT_STARTED -> BLOCKED | Product/state documents refined; 15 invariant mappings and local links checked. Required git status/diff verification blocked: supplied directory has no .git metadata. Snapshot whitespace review used as supplemental evidence; human walkthrough pending. |
| 2026-12-27 | PLAN-001 | BLOCKED -> DONE | Git available at 7c8635b; git diff --check passed. Rechecked 15 invariant mappings, 23 task references and local links; payment walkthrough delivered in chat. Phase 00 design approval remains separate. |
| 2026-12-27 | PLAN-002 | NOT_STARTED -> DONE | Seven Mermaid sources parse successfully; context/container/Inventory ports and booking, payment, expiry, fan-out reviewed against states/topology. Routing/failure ownership and two walkthroughs documented; git diff --check and scope checks passed. |
| 2026-12-27 | PLAN-001 | DONE -> DONE (amendment) | Review fixed stale BLOCKED note; PO-decided sale-window rule added (PRD, STATE_MACHINES, INV-16, diagram 05, overview row). 16/16 invariant mappings, links and git diff --check passed; 7 diagrams parse on a copy (repo diagram 03 lacks final newline, untouched). Human walkthrough pending. |
