# TicketFlow — Phase Outcomes & Task-by-Task Learning Map

> Purpose: show exactly what each phase adds, what each task teaches, how to verify it, and what you will have learned if you stop after that phase.
>
> Status remains tracked only in the root `TODO.md`. This document explains outcomes; it is not a second status tracker.

## How to use this roadmap

- Complete **one Task ID at a time**. Do not ask Codex to implement an entire phase in one prompt.
- A task is complete only when code/docs are added, acceptance criteria pass, verification evidence is recorded, and `TODO.md` is updated.
- Every implementation task should include focused tests. Phase 10 adds reusable test infrastructure and larger load/chaos campaigns; testing does **not** start only in Phase 10.
- Stop after any phase if needed. The phase exit result below tells you what is genuinely complete and what is still missing.
- If you stop, keep the branch and the last verified `TODO.md`; unfinished tasks remain unchecked or in progress.

## Phase map at a glance

| Phase | Tasks | What you get at the end | Can stop here? |
|---|---:|---|---|
| 00 — Product & Architecture | 3 | Approved problem definition, invariants, diagrams, contracts and ADRs | Yes — design portfolio, no running app yet |
| 01 — Repository & Developer Foundation | 5 | Next.js + .NET skeleton, local dependencies, build/test/CI workflow | Yes — runnable engineering foundation |
| 02 — Core Booking & Inventory | 5 | Event APIs, booking, atomic reservation, idempotency and expiry | **Yes — first meaningful backend MVP** |
| 03 — Reliable Messaging | 4 | Outbox, relay, RabbitMQ delivery and idempotent consumers | **Yes — reliable event-delivery milestone** |
| 04 — Payment & Saga | 4 | Complete booking workflow with success, failure, unknown-payment recovery | **Yes — strongest core System Design milestone** |
| 05 — Queue, Ticket Issuance, Notifications & DLQ | 5 | Asynchronous acceptance, competing consumers, digital ticket issuance, email/in-app notifications and DLQ | Yes — queue-based traffic and downstream fan-out |
| 06 — CQRS & Cache | 3 | Separate read projection, Redis Cache-Aside and stampede protection | Yes — scalable read-side milestone |
| 07 — Rate Limiting & Resilience | 4 | Token Bucket, timeout/retry, Circuit Breaker, Bulkhead and degradation | Yes — resilience milestone |
| 08 — Frontend Experience | 3 | User can browse events, book asynchronously and inspect history/status | Yes — user-facing product milestone |
| 09 — Observability | 3 | Traces, metrics, dashboards, alerts and runbooks | Yes — operational visibility milestone |
| 10 — Testing & Evidence | 5 | Reproducible concurrency, load, chaos and benchmark reports | **Yes — strongest evidence for CV/interviews** |
| 11 — Microservices Evolution (optional) | 3 | Evidence-based decision and optional Inventory/Payment extraction | Optional — not needed to call core project complete |

Core backlog: 44 tasks. Optional architecture-evolution backlog: 3 tasks.

---

# Phase 00 — Product & Architecture Baseline

**Objective:** decide what is being built and why before generating application code.

### PLAN-001 — Product requirements, business rules & invariants
- **Add:** actors, user journeys, MVP scope/non-goals, booking/reservation/payment states, non-functional requirements.
- **Why:** architecture must solve explicit business requirements. This task defines the rules that all later code must preserve.
- **Learn:** functional vs non-functional requirements, domain invariants, source of truth, strong vs eventual consistency.
- **Verify:** walk through payment success, definitive failure, timeout and unknown outcome; check every invariant maps to a future test.
- **Output:** PRD, business rules, inventory invariants and state-machine definitions.

### PLAN-002 — System context, containers & critical sequence diagrams
- **Add:** C4 context/container diagrams and sequences for booking acceptance, hold, payment, confirmation, compensation, expiry and broker outage.
- **Why:** prevent the AI and future contributors from inventing incompatible service boundaries or failure behavior.
- **Learn:** C4, sequence diagrams, sync vs async boundaries, trust boundaries, failure ownership.
- **Verify:** trace each sequence end-to-end; explain where a ticket remains held during an unknown payment result; prove accepted work survives RabbitMQ outage through PostgreSQL Outbox.
- **Output:** Mermaid diagrams and system overview.

### PLAN-003 — API contracts, event envelope & ADRs
- **Add:** API request/response contracts, `202 Accepted` booking response/status lookup, versioned event envelope, initial architecture decision records.
- **Why:** frontend, API and workers need stable contracts; decisions need recorded context and trade-offs.
- **Learn:** API design, event schema/versioning, correlation ID, causation ID, ADRs.
- **Verify:** validate OpenAPI/JSON examples when available; every ADR states context, decision, alternatives, trade-offs and consequences.
- **Output:** contract documents and ADRs.

**Stop result:** you have a coherent System Design package and can explain the business problem and architecture. There is no application yet. This is a valid design-only milestone, but not yet a working product.

---

# Phase 01 — Monorepo & Developer Foundation

**Objective:** create a repeatable local environment and empty application hosts, without implementing business logic.

### REPO-001 — Initialize root monorepo structure and scripts
- **Add:** root layout for `frontend/`, `backend/`, `infrastructure/`, `docs/`, `tests/`, `prompts/`, `scripts/`; `.gitignore`, `.editorconfig`, README.
- **Why:** keep Next.js and .NET in one repository while preserving separate toolchains.
- **Learn:** monorepo boundaries, repository hygiene, repeatable developer workflow.
- **Verify:** inspect Git status and ensure build outputs, secrets and local volumes are not tracked.

### BE-001 — Create .NET solution, API host, Worker host and module boundaries
- **Add:** .NET 10 solution, ASP.NET Core API host, .NET Worker host, Events/Bookings/Inventory/Payments/Tickets/Notifications/ReadModel module boundaries, DI composition and health checks. Demonstrate Hexagonal Architecture in Inventory with separate Domain/Application/Infrastructure boundaries, an inbound use-case port and outbound persistence port/adapter.
- **Why:** establish the backend runtime and separate HTTP handling from background processing while keeping business/domain code independent from transport and persistence frameworks.
- **Learn:** ASP.NET Core composition root, DI, Worker Service, Modular Monolith, Hexagonal Architecture, Ports & Adapters, dependency direction and host lifecycle.
- **Verify:** build/test; verify Domain has no framework/persistence dependency; fake outbound adapter unit test; API and Worker invoke the same application use case.
- **Verify:** `dotnet build`, `dotnet test`, run API health endpoint, start/stop worker gracefully.

### FE-001 — Create Next.js shell and typed API boundary
- **Add:** Next.js App Router app, shared layout/navigation, placeholder event/booking routes, typed API client and centralized error handling.
- **Why:** establish a frontend that consumes backend contracts without owning business correctness.
- **Learn:** App Router, server/client component boundaries, typed API integration, loading/error states.
- **Verify:** install from lockfile, run dev server, open placeholder routes, lint and typecheck.

### INFRA-001 — Add PostgreSQL, RabbitMQ and Redis with Docker Compose
- **Add:** local containers, health checks, persistent volumes, management UI, safe local environment variables and setup instructions.
- **Why:** later patterns need real infrastructure behavior; mocks alone cannot verify locks, broker confirms or Redis atomic operations.
- **Learn:** containerized dependencies, readiness vs liveness, persistence, local infrastructure.
- **Verify:** `docker compose config`, start containers, inspect health and connect to each dependency.

### DEV-001 — Add formatting, build/test scripts and CI quality gates
- **Add:** canonical frontend/backend commands, CI workflow, format/lint/typecheck/build/test gates.
- **Why:** make every task verifiable and prevent regressions.
- **Learn:** CI pipeline, quality gates, reproducible builds and automated checks.
- **Verify:** run all documented commands; confirm a deliberately failing check fails CI when practical.

**Stop result:** you have a clean monorepo with Next.js and .NET hosts, local PostgreSQL/RabbitMQ/Redis and repeatable checks. There is still no ticket-booking business flow.

---

# Phase 02 — Core Domain, Booking & Inventory Correctness

**Objective:** build the first real backend product slice and prove that inventory cannot be oversold.

### DB-001 — Database schemas, EF Core migrations and persistence baseline
- **Add:** event, inventory, booking, reservation, payment/idempotency tables as appropriate; module-owned schemas; check/unique constraints; migrations.
- **Why:** create durable data structures and let PostgreSQL enforce basic invariants.
- **Learn:** relational modeling, EF Core/Npgsql, migrations, constraints, schema ownership.
- **Verify:** apply migrations to a clean database; test constraints with invalid data; inspect indexes and schema.

### EVT-001 — Event creation and public event query APIs
- **Add:** create/manage events and query event list/details with capacity and sale metadata.
- **Why:** provide the business object that users are booking.
- **Learn:** REST API design, validation, pagination/filtering basics, domain boundaries.
- **Verify:** API integration tests for create/read, invalid input, not found and capacity setup.

### INV-001 — Atomic inventory reservation and overselling protection
- **Add:** atomic conditional PostgreSQL update that moves quantity from available to held; create reservation in the same transaction; reject insufficient capacity.
- **Why:** 5,000 users may press Book Now for only 100 tickets. Correctness must not depend on a prior non-atomic read.
- **Learn:** race conditions, atomic UPDATE, row-level locks, transaction boundaries, hot-row contention.
- **Verify:** concurrent integration test; assert `available >= 0`, `held >= 0`, `sold >= 0`, `available + held + sold = total`, and `held + sold <= total`.
- **Output:** inventory correctness tests and query/index notes.

### BKG-001 — Booking lifecycle and API idempotency
- **Add:** create booking intent, connect it to reservation, return booking ID/status, store idempotency key + request hash + result.
- **Why:** retries from browser/network must not create duplicate bookings.
- **Learn:** idempotent APIs, uniqueness constraints, request hashing, booking state transitions.
- **Verify:** same key/same payload returns same logical result; same key/different payload conflicts; concurrent duplicate requests create one booking.

### EXP-001 — Reservation Expiry Worker with race-safe state transition
- **Add:** .NET background worker scans bounded batches of expired HELD reservations; atomically marks eligible reservations expired, releases inventory and records the resulting event/outbox intent as designed.
- **Why:** unpaid holds must eventually return tickets to available inventory without releasing tickets that are being committed or have unknown payment status.
- **Learn:** background workers, polling, indexes, `FOR UPDATE SKIP LOCKED` or conditional transitions, race-safe state changes, clock/time handling.
- **Verify:** expire a hold and see available quantity increase once; race expiry against commit; run multiple workers and prove no double release; prove PAYMENT_PENDING/UNKNOWN is not unsafely released.

**Stop result — First meaningful backend MVP:** events can be created/read; a user can request a booking; inventory reservation is concurrency-safe; duplicate requests are idempotent; abandoned holds expire. Payment, Outbox/RabbitMQ and full Saga are not implemented yet.

---

# Phase 03 — Reliable Messaging: Outbox, Inbox & RabbitMQ

**Objective:** reliably move committed business changes into asynchronous messaging without pretending delivery is exactly once.

### MSG-001 — Versioned message envelope and RabbitMQ topology
- **Add:** command exchange/`booking.commands` work queue plus topic exchange with independent `ticket-issuance.queue`, `notification.queue` and `readmodel.queue` subscribers. Verify `BookingConfirmed` fan-out and subscriber failure isolation.
- **Why:** producers and consumers need stable routing and traceable message identity.
- **Learn:** RabbitMQ exchanges/queues/bindings, message envelopes, routing, schema evolution.
- **Verify:** publish a sample message and observe it arrive at the intended queue; validate envelope fields and routing.

### OUT-001 — Reusable transactional Outbox persistence
- **Add:** write business state and an Outbox record in the same PostgreSQL transaction for Booking/Inventory and allow downstream Ticket module reuse.
- **Why:** eliminate the dual-write gap between database commit and broker publish.
- **Learn:** transactional Outbox, atomic database writes, eventual publishing.
- **Verify:** commit business row + outbox row together; force rollback and prove neither persists; stop RabbitMQ and prove outbox remains pending.

### OUT-002 — Outbox Relay with publisher confirms and bounded retry
- **Add:** worker claims pending outbox records in batches, publishes to RabbitMQ, waits for publisher confirm, then marks published; bounded retry/error state.
- **Why:** move committed events to the broker and recover from relay/broker failures.
- **Learn:** publisher confirms, polling relay, `SKIP LOCKED`, at-least-once delivery, crash windows.
- **Verify:** publish event and consume it; stop broker and observe backlog; simulate crash after confirm but before marking published and prove duplicate publication is safe.

### INBOX-001 — Idempotent consumer Inbox/deduplication
- **Add:** consumer inbox/processed-message record with unique key; persist dedup marker and business side effect in one transaction; ACK after commit.
- **Why:** RabbitMQ redelivery and relay crash windows can deliver the same message more than once.
- **Learn:** at-least-once delivery, consumer idempotency, inbox pattern, ACK timing.
- **Verify:** deliver same message twice; assert one side effect; crash before ACK and verify redelivery does not duplicate the effect.

**Stop result — Reliable messaging milestone:** database changes can produce messages through Outbox; RabbitMQ transports them; consumers deduplicate repeated delivery. Payment/Saga may still be absent. You have learned why “exactly once” is not a realistic end-to-end claim here.

---

# Phase 04 — Payment Simulation & Saga Orchestration

**Objective:** turn booking into a recoverable multi-step workflow with explicit compensation and unknown-outcome handling.

### PAY-001 — Deterministic Payment Simulator
- **Add:** simulated payment operations with configurable SUCCESS, definitive DECLINE/FAILURE, TIMEOUT and UNKNOWN/response-lost scenarios; transaction reference and idempotency.
- **Why:** test payment failure modes without a real payment provider or nondeterministic random tests.
- **Learn:** payment state vs request state, side effects, payment idempotency, deterministic fault simulation.
- **Verify:** repeat an operation with the same key; simulate response loss after successful charge; query the stored payment result.

### SAGA-001 — Persisted Booking Saga Orchestrator state machine
- **Add:** durable Saga instance and step transitions for reserve inventory → authorize/process payment → confirm booking/inventory → publish confirmation.
- **Why:** coordinate business steps across module/message boundaries and recover after process restart.
- **Learn:** Saga orchestration, state machines, persisted workflow state, command/event correlation.
- **Verify:** successful end-to-end Saga; stop worker mid-step, restart it, and prove it resumes from persisted state without duplicating effects.

### SAGA-002 — Compensation and PAYMENT_UNKNOWN safety path
- **Add:** compensation to release inventory only after definitive payment failure; explicit PAYMENT_UNKNOWN path that holds/reconciles rather than releasing blindly.
- **Why:** a timeout does not prove the payment failed; premature release can sell the same ticket twice.
- **Learn:** compensating transactions, uncertain outcomes, idempotent compensation, consistency across steps.
- **Verify:** definitive decline releases once; payment succeeds but response is lost, then reconciliation confirms success and booking commits; unknown outcome never triggers unsafe release.

### REC-001 — Saga timeout, reconciliation and stuck-work alerts
- **Add:** worker finds overdue Saga steps, schedules retries/reconciliation, identifies stuck compensation and emits operational signals.
- **Why:** durable state still needs active recovery; a persisted Saga can remain stuck forever without a recovery process.
- **Learn:** workflow deadlines, reconciliation, recovery loops, operational alerting.
- **Verify:** create an intentionally stuck Saga; see it detected and reconciled or alerted; prove repeated recovery is idempotent.

**Stop result — Strongest core System Design milestone:** a complete booking workflow handles success, decline, timeout/unknown payment, compensation, worker restart and stuck-work recovery. This is a strong point to stop and document if the project becomes too large.

---

# Phase 05 — Queue Load Leveling, Competing Consumers & DLQ

**Objective:** accept bursts of booking requests without requiring the API request to wait for the full workflow.

### QUEUE-001 — Asynchronous booking acceptance through Outbox-backed command queue
- **Add:** API stores a booking intent and command/outbox record, returns `202 Accepted` + booking ID; worker processes command and updates status.
- **Why:** separate fast request acceptance from slower booking orchestration.
- **Learn:** asynchronous request/reply, `202 Accepted`, queue load leveling, polling/status endpoint.
- **Verify:** submit request and receive 202; inspect command in queue; consume it; booking status moves from QUEUED/PENDING to a terminal or intermediate state.

### QUEUE-002 — Competing consumers, prefetch and backpressure
- **Add:** multiple worker instances consume the same workload; configure prefetch and concurrency limits; scale worker count.
- **Why:** improve throughput while preventing workers from overwhelming PostgreSQL or downstream dependencies.
- **Learn:** competing consumers, prefetch, backpressure, queue depth/lag, throughput vs concurrency.
- **Verify:** run 1/2/4 workers under the same workload; compare throughput, latency, queue depth and DB connections; prove idempotency remains correct.

### TICKET-001 — Ticket Issuance Worker and TicketIssued event
- **Add:** consume BookingConfirmed, create one ticket per purchased quantity, persist Inbox + ticket rows + TicketIssued Outbox atomically, and publish TicketIssued.
- **Learn:** Pub/Sub, idempotent issuance, unique constraints, downstream Outbox and ticket token/QR payload lifecycle.
- **Verify:** quantity 3 creates exactly 3 tickets; duplicate delivery/crash does not create more; TicketIssued fans out to Notification and Read Model.

### NOTIF-001 — Notification subscriber with email and in-app delivery
- **Add:** independent notification queue, durable delivery intents, in-app notifications, SMTP adapter and Mailpit local sink.
- **Learn:** idempotent notification intake, external side-effect failure, retry and delivery-state tracking.
- **Verify:** Mailpit receives test email; duplicate events create one intent; notification outage does not block other subscribers. Document SMTP crash-after-send duplicate window.

### DLQ-001 — Bounded retry, delayed retry and Dead Letter Queue
- **Add:** retry classification, bounded attempts, delayed retry/backoff, poison-message routing to DLQ, inspection/replay policy.
- **Why:** transient errors deserve retry; permanent failures must not loop forever.
- **Learn:** retry policy, poison messages, DLQ, redelivery, operational replay.
- **Verify:** transient fault eventually succeeds; permanently invalid message reaches DLQ; no infinite requeue loop; replay is safe after correcting the cause.

**Stop result — Queue-based traffic and downstream fan-out milestone:** API can quickly accept booking work while workers process it at controlled speed. Ticket Issuance, Notification and Read Model receive independent copies of domain events. You can demonstrate queue backlog, consumer scaling, backpressure, retry and DLQ.

---

# Phase 06 — CQRS Read Model & Redis Caching

**Objective:** separate read-optimized projections from authoritative write state and protect the read path.

### READ-001 — CQRS read projections from domain events
- **Add:** independent `readmodel.queue` Pub/Sub subscriber; project BookingConfirmed, BookingFailed, ReservationExpired and TicketIssued without sharing its queue with other consumers.
- **Add:** read-model tables and consumers that project events into event/booking query views.
- **Why:** read queries should not have to join or burden the transactional write model for every listing/dashboard view.
- **Learn:** CQRS, projection handlers, eventual consistency, projection rebuild/replay considerations.
- **Verify:** publish a domain event; observe read model update; measure projection lag; ensure booking write correctness does not depend on the projection being fresh.

### CACHE-001 — Redis Cache-Aside for public event reads
- **Add:** cache-aside read path for event list/details, cache key design, TTL and invalidation/update policy.
- **Why:** reduce repeated read database queries and improve read latency.
- **Learn:** cache-aside, cache key design, TTL, invalidation, cache hit/miss.
- **Verify:** first request is miss and queries DB; next request is hit; update/expiry follows documented invalidation policy.

### CACHE-002 — Stampede protection with TTL jitter, coalescing and stale fallback
- **Add:** randomized TTL jitter, single-flight/coalescing or distributed refresh coordination, bounded stale response policy.
- **Why:** many requests can miss the same expired hot key and overwhelm the database.
- **Learn:** cache stampede, thundering herd, stale-while-revalidate, cache resilience.
- **Verify:** expire a popular key under concurrent reads; compare DB query counts with/without coalescing; stop Redis and verify safe read fallback.

**Stop result — Read-side milestone:** event and booking read models are eventually consistent; public event reads use Redis; cache expiry and Redis failure are handled. Inventory authorization still always checks PostgreSQL.

---

# Phase 07 — Rate Limiting & Resilience

**Objective:** protect the system from abusive/bursty traffic and dependency failures.

### RATE-001 — Distributed Token Bucket with Redis Lua
- **Add:** shared token-bucket state and atomic Lua script; define limits by user/IP/event/global scope; return 429/Retry-After when limited.
- **Why:** control request admission during flash-sale spikes before work consumes backend capacity.
- **Learn:** Token Bucket, burst vs sustained rate, distributed rate limiting, atomic Redis scripts.
- **Verify:** exhaust bucket, observe rejection, wait for refill, observe acceptance; run against multiple API instances and prove quota is shared.

### RES-001 — Timeout and bounded retry with exponential backoff/jitter
- **Add:** explicit request/operation deadlines, retryable error classification, bounded attempts, exponential backoff and jitter.
- **Why:** transient network failures should be recoverable without indefinite waiting or retry storms.
- **Learn:** timeout, retry safety, exponential backoff, jitter, total deadline, idempotency interaction.
- **Verify:** inject transient failure and observe bounded retry; verify permanent failure is not retried; assert payment operations reuse idempotency and reconcile unknown results.

### RES-002 — Circuit Breaker for payment dependency
- **Add:** closed/open/half-open state policy around the payment dependency, metrics and recovery behavior.
- **Why:** stop repeatedly calling an unhealthy dependency and exhausting resources.
- **Learn:** Circuit Breaker, failure thresholds, sampling window, recovery probes.
- **Verify:** force repeated payment failures; observe circuit open; restore service; observe half-open probes and close after recovery.

### RES-003 — Bulkhead and Graceful Degradation
- **Add:** separate concurrency/resource limits for read, booking, payment and notification work; define fallback behavior for Redis/RabbitMQ/notification/payment/read-model failures.
- **Why:** one slow subsystem must not consume all resources or disable unrelated critical capabilities.
- **Learn:** Bulkhead, resource isolation, graceful degradation, fallback vs authoritative data.
- **Verify:** overload read or notification path and confirm booking retains capacity; stop Redis and use safe cache fallback; stop RabbitMQ and retain committed events in Outbox; unknown payment stays recoverable.

**Stop result — Resilience milestone:** the project demonstrates admission control, bounded retries, circuit breaking, resource isolation and explicit degraded modes. This is a strong technical milestone even before the full UI is complete.

---

# Phase 08 — Frontend Booking Experience

**Objective:** provide a usable interface for the backend workflows already built.

### UI-001 — Event listing and detail UI
- **Add:** event listing/detail pages, loading/empty/error states, capacity display and API integration.
- **Why:** make event APIs visible and usable.
- **Learn:** frontend data fetching, typed API contracts, UI states.
- **Verify:** browse events, open details, handle API empty/error/loading responses.

### UI-002 — Booking submission and asynchronous status UX
- **Add:** booking form, idempotency key per user action, submit behavior for `202 Accepted`, status polling or equivalent update mechanism, pending/success/failure/unknown states.
- **Why:** asynchronous booking must not be presented as instantly confirmed.
- **Learn:** async UX, idempotent client retries, polling/status lifecycle, honest status presentation.
- **Verify:** submit booking, receive booking ID, observe queued/pending then confirmed/failed; simulate timeout and duplicate click.

### UI-003 — Booking history and resilient user-facing states
- **Add:** history page, booking detail/status, expired/unknown/failed states, retry guidance and accessible error messages.
- **Why:** users need to understand what happened after leaving the booking screen.
- **Learn:** state-driven UI, eventual consistency UX, user-facing error handling.
- **Verify:** view historical bookings across terminal/intermediate states; handle temporarily stale read model and API unavailable state.

**Stop result — User-facing product milestone:** a user can browse events, submit a booking and inspect its status/history. This phase adds product completeness, not new core distributed-system guarantees.

---

# Phase 09 — Observability & Monitoring Dashboard

**Objective:** make the system explainable while it is running and failing. Basic health checks/logs should already exist from Phase 01; this phase completes end-to-end telemetry.

### OBS-001 — Instrument API, workers and messaging with OpenTelemetry
- **Add:** traces, metrics and structured logs; propagate trace/correlation IDs through HTTP, workers, Outbox and RabbitMQ; instrument key business operations.
- **Why:** logs from isolated processes are insufficient to reconstruct one booking's path.
- **Learn:** observability signals, context propagation, distributed tracing, RED/USE metrics and cardinality.
- **Verify:** create one booking and follow its trace across API/worker/consumer; trigger a failure and locate it by correlation/trace ID.

### OBS-002 — Grafana dashboards
- **Add:** dashboards for system health, booking/inventory, Saga, messaging/Outbox, database/concurrency, Redis/cache and worker health.
- **Why:** turn raw telemetry into operational answers.
- **Learn:** metric design, PromQL, dashboard panels, SLI/SLO concepts.
- **Verify:** generate known traffic/failure and confirm the expected panels change; inspect trace from Grafana/Tempo.

### OBS-003 — Alert rules and operational runbooks
- **Add:** alerts for stuck Saga, payment unknown deadline, DLQ growth, outbox lag, queue growth, DB pool saturation, API latency and invariant violation; symptom/diagnosis/remediation runbooks.
- **Why:** a dashboard only helps when someone knows what needs attention and what safe action to take.
- **Learn:** alert thresholds, severity, alert fatigue, incident triage and runbooks.
- **Verify:** trigger test alert, follow the runbook, restore system and confirm alert clears.

**Stop result — Operational visibility milestone:** you can observe a booking end-to-end, identify bottlenecks/failures and follow a documented recovery procedure.

---

# Phase 10 — Automated Verification, Load & Chaos Testing

**Objective:** produce repeatable evidence that the architecture's claims hold under concurrency and failures.

### TEST-001 — Testcontainers integration test infrastructure
- **Add:** reusable PostgreSQL/RabbitMQ/Redis containers, migrations, fixtures, isolation and cleanup for integration tests.
- **Why:** locking, transaction and broker guarantees must be tested against real infrastructure behavior, not only mocks.
- **Learn:** Testcontainers, integration-test lifecycle, deterministic fixtures.
- **Verify:** run tests with local services stopped; run suite twice to detect state leakage.

### TEST-002 — Overselling, idempotency and reservation-race tests
- **Add:** 5,000-attempt/100-capacity profile (with smaller CI profile), duplicate-key tests, expiry-vs-commit race tests and invariant assertions.
- **Why:** correctness must be proven under contention, not inferred from code review.
- **Learn:** concurrency test design, invariant-based testing, race reproduction, deterministic time.
- **Verify:** all invariants hold; record actual environment and results; do not claim the laptop sustained a target unless it did.

### TEST-003 — k6 baseline, stress, spike, soak and worker-scaling suites
- **Add:** scripts for read and booking workloads; baseline/stress/spike/soak; worker-count comparisons; thresholds and environment metadata.
- **Why:** quantify latency, throughput, error rate and queue behavior under different loads.
- **Learn:** VUs/arrival rate, p50/p95/p99, throughput, bottleneck analysis, load-generator limits.
- **Verify:** progressive load runs; save summary and machine/SUT configuration.

### TEST-004 — Fault-injection and recovery tests
- **Add:** Toxiproxy or controlled container stops; network latency/disconnects; relay/consumer/Saga worker crash windows; dependency outage/recovery scripts.
- **Why:** prove recovery after failure, not merely failure detection.
- **Learn:** chaos testing, failure windows, graceful shutdown, recovery testing.
- **Verify:** capture before/after DB state, logs, metrics and traces; restore dependencies and confirm backlog/reconciliation recovers.

### TEST-005 — Benchmark report and inventory contention comparison
- **Add:** benchmark single-row inventory baseline; measure lock wait, transaction latency, throughput and connection pool saturation; prototype buckets/serialized processing only if data justifies it.
- **Why:** optimization must be evidence-based; table partitioning alone does not split one hot row.
- **Learn:** hot-row contention, lock waits, bottleneck diagnosis, optimization trade-offs.
- **Verify:** same workload/environment for baseline and experiment; both preserve invariants; document performance and complexity trade-offs.

**Stop result — Evidence milestone:** this is the strongest proof package for a CV/interview: correctness tests, reproducible load results, failure/recovery evidence and measured architecture trade-offs.

---

# Phase 11 — Optional Architecture Evolution to Microservices

**Objective:** decide whether service extraction is justified, then perform it only if the evidence supports it.

### ARCH-EX-001 — Service-extraction ADR
- **Add:** compare staying modular monolith vs extracting Inventory and/or Payment using measured ownership, load and operational requirements.
- **Why:** microservices add network failure, deployment, data ownership and on-call cost; they should solve a demonstrated problem.
- **Learn:** bounded contexts, extraction strategy, operational trade-offs, architecture decision-making.
- **Verify:** ADR cites metrics and alternatives; choosing to remain a modular monolith is an acceptable result.

### MS-001 — Extract Inventory service (optional)
- **Add:** independent Inventory API/worker and data ownership; preserve atomic reservation and Outbox inside Inventory boundary.
- **Why:** explore independent scaling/deployment while preserving the central correctness invariant.
- **Learn:** service extraction, service contracts, data ownership, network failure, per-service Outbox.
- **Verify:** rerun overselling suite; inject network timeout; verify no invariant regression.

### MS-002 — Extract Payment service (optional)
- **Add:** independent Payment API/worker and database ownership; preserve payment idempotency and status reconciliation.
- **Why:** isolate payment failure/security/deployment boundary.
- **Learn:** service isolation, contract versioning, timeout semantics, reconciliation, sensitive telemetry handling.
- **Verify:** rerun failure/unknown/reconciliation suite; kill service mid-operation; test contract compatibility.

**Stop result:** you have practiced architecture evolution. This phase is optional; do not start it just to claim “microservices” on a CV.

---

## What is complete if you stop at each milestone?

| Stop after | You can honestly claim you have completed | Still missing |
|---|---|---|
| Phase 00 | Requirements, invariants, C4/sequence design, contracts and ADRs | Application implementation and runtime proof |
| Phase 01 | Next.js/.NET monorepo, API/Worker skeleton, local infrastructure and CI | Ticket domain behavior |
| Phase 02 | Event APIs, atomic inventory reservation, booking idempotency, reservation expiry | Reliable messaging, payment, Saga, cache, queue |
| Phase 03 | Outbox/Relay/Inbox, RabbitMQ, at-least-once + deduplication | Payment orchestration and full booking lifecycle |
| Phase 04 | Payment simulator, persisted Saga, compensation, unknown-payment reconciliation and stuck-work recovery | Queue load leveling, CQRS/cache, resilience policies, frontend |
| Phase 05 | Async booking acceptance, competing consumers, prefetch/backpressure, retry and DLQ | CQRS/cache, full resilience, frontend, dashboard |
| Phase 06 | CQRS read projections, Redis Cache-Aside, stampede protection and stale fallback | Token Bucket, Circuit Breaker/Bulkhead, polished UI |
| Phase 07 | Token Bucket, timeout/retry/jitter, Circuit Breaker, Bulkhead and Graceful Degradation | Complete user-facing experience and final evidence campaign |
| Phase 08 | End-user event browsing, booking and history/status UX | Complete dashboards/alerts and final performance/chaos reports |
| Phase 09 | End-to-end traces, metrics, dashboards, alerts and runbooks | Comprehensive repeatable load/chaos evidence |
| Phase 10 | Reproducible correctness, load, chaos and benchmark evidence | Optional Microservices extraction |
| Phase 11 | Evidence-based service extraction or documented decision to remain modular monolith | Nothing required for core TicketFlow scope |

## Important sequencing notes

1. **Do not defer all testing to Phase 10.** Every task in Phases 02–09 must add focused tests. Phase 10 builds reusable infrastructure and runs larger campaigns.
2. **Do not defer all observability to Phase 09.** Add health checks and diagnostic logs in Phase 01; add correlation IDs and basic metrics as workflows appear; Phase 09 completes cross-process tracing, dashboards and alerts.
3. **A practical early UI option:** after `EVT-001` is done, `UI-001` has its dependencies satisfied and can be pulled forward with human approval. `UI-002` still depends on asynchronous booking (`QUEUE-001`).
4. **Strongest stopping point:** finish Phase 04. You will have a real, recoverable booking workflow and the most important distributed transaction patterns, without needing all advanced scaling or UI work.
5. **Strongest CV evidence point:** finish Phase 10. You will be able to show measured correctness, reliability and performance, not just a technology list.
6. **AI context/token control:** ask Codex to implement one Task ID per session. Each prompt should name the task, link its task specification and require focused tests plus close-out. If one task proves too broad, split it into smaller child tasks in the task specification before coding; do not ask AI to solve an entire phase at once.
