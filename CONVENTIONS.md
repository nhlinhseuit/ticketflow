# TicketFlow Engineering Conventions

This document is the shared source for human and AI engineering practices. `AGENTS.md` tells Codex how to work; this file defines how the product should be built.

## 1. Product and architecture
- Product: high-concurrency flash-sale / General Admission ticket booking system.
- Initial deployment: **modular monolith** with ASP.NET Core API host and .NET Worker host. Modules are in-process and have explicit ownership. Do not start with networked microservices.
- Frontend: Next.js + TypeScript in `frontend/ticketflow-web`.
- Backend: C# / ASP.NET Core targeting .NET 10 LTS in `backend`.
- PostgreSQL is the source of truth for event capacity, reservations, bookings, payment simulator state and durable workflow state.
- Redis is a performance/coordination dependency, never the authority for inventory or payment outcomes.
- Mailpit is introduced with NOTIF-001 as a local SMTP sink; no real email credentials/provider are required for the learning project.
- RabbitMQ transports durable commands/events. It does not replace PostgreSQL transactions.
- Service extraction is optional and requires benchmark evidence plus an ADR.

## 2. Non-negotiable business invariants
1. For each event: `available_quantity + held_quantity + sold_quantity = total_quantity`.
2. Every inventory quantity is non-negative.
3. `sold_quantity + active_held_quantity <= total_quantity`.
4. A reservation can be committed, expired or released only through a legal conditional state transition.
5. Inventory decrement/increment and reservation state change occur in one PostgreSQL transaction.
6. A payment timeout is an unknown outcome, not a decline. Reconcile before compensation.
7. A booking API retry with the same idempotency key and same payload must not create a second booking.
8. Message consumers are idempotent. Assume at-least-once delivery.
9. No booking decision is based on cached availability.
10. Never hold database locks/transactions across remote calls or broker waits.

## 3. Backend coding conventions
- Use nullable reference types and explicit types at public boundaries.
- Use async APIs for I/O and propagate `CancellationToken` through request/worker/database paths.
- Keep controllers/endpoints thin. Put use cases in application services and business invariants in domain/application boundaries.
- Use constructor injection; do not use service locator or global mutable state.
- Validate options at startup. Keep configuration in options classes and environment variables; never commit secrets.
- Use UTC (`DateTimeOffset`/PostgreSQL `timestamptz`) for instants. Use `TimeProvider` or an injectable clock for time-dependent tests.
- Use EF Core/Npgsql for ordinary persistence and migrations. Use explicit SQL (Npgsql/Dapper) when atomic conditional updates, locking or `SKIP LOCKED` must be obvious and measurable.
- Keep transactions short. Do not perform HTTP, payment, RabbitMQ publish or notification work inside a database transaction.
- Prefer explicit domain status enums/state transitions over arbitrary string state changes.
- Do not add abstractions without a concrete second use case or testing need.

## 4. Module boundaries and Hexagonal Architecture
- Initial business modules: Events, Bookings, Inventory, Payments, Tickets, Notifications and ReadModel. Messaging/Workers are technical hosts/infrastructure, not business owners of all data.
- Use Hexagonal Architecture (Ports & Adapters) as the backend dependency rule. Domain is independent of frameworks and infrastructure. Application use cases expose inbound ports and depend on outbound ports. Infrastructure implements outbound adapters. HTTP endpoints and message consumers are inbound adapters that call application use cases.
- Demonstrate the full, enforceable boundary first in Inventory: `Inventory.Domain` has no project dependencies; `Inventory.Application` depends on Domain; `Inventory.Infrastructure` depends on Application/Domain and implements outbound ports; API/Worker hosts compose adapters and call application ports. Do not create abstractions without a concrete boundary or test need.
- Keep controllers/endpoints and RabbitMQ consumers thin. They validate/translate transport data, invoke an inbound use case, and map the result; they do not contain business rules.
- Each module owns its tables and migrations/schema conventions.
- Cross-module reads/writes go through application contracts/commands/events, not direct table access.
- Same PostgreSQL database is allowed in the modular-monolith stage. A shared database does not mean shared ownership.
- A module's business state and its outbox record must share a transaction when they form one atomic change.

## 5. Messaging conventions
- Use a versioned envelope containing message ID, type, schema version, occurrence time, correlation ID, causation ID, aggregate ID and payload.
- Use persistent messages, durable topology, publisher confirms and manual consumer acknowledgements for durable business work.
- Separate command work distribution from domain-event Pub/Sub. `booking.commands` is a work queue consumed by competing booking workers. Domain events publish to a topic exchange and fan out to independent queues: `readmodel.queue`, `notification.queue`, and `ticket-issuance.queue`. Do not bind independent subscribers to one shared queue when each subscriber must receive its own copy.
- Each subscriber has its own inbox/deduplication scope, retry/DLQ policy, metrics and failure isolation. A slow/failing notification consumer must not block ticket issuance or read projections.
- `BookingConfirmed` is consumed independently by Ticket Issuance, Notification and Read Model. `TicketIssued` is consumed independently by Notification and Read Model. `BookingFailed` and `ReservationExpired` are consumed by Notification and Read Model.
- Outbox row is committed with business data; relay publishes later and marks it published only after broker confirmation.
- A crash after publish confirmation but before marking published may create a duplicate. This is expected.
- Inbox/deduplication record and consumer business side effect must share a database transaction.
- ACK only after durable consumer transaction commit.
- Ticket issuance persists one ticket per booked quantity and its `TicketIssued` outbox event atomically; uniqueness on `(booking_id, ticket_ordinal)` prevents duplicates.
- Notification intake persists idempotent delivery intents/in-app notifications before ACK. External email delivery is not exactly-once: a crash after SMTP/provider acceptance but before marking SENT can cause a duplicate. Document this limitation and use provider idempotency where available.
- Retry only classified transient failures; use bounded attempts, exponential backoff and jitter. Permanent/poison messages go to DLQ.
- DLQ replay must remain idempotent and have an operator procedure.
- Do not claim exactly-once delivery.

## 6. Saga and payment conventions
- Saga state is persisted; never keep the only workflow state in process memory.
- Persist current step, status, attempt count, timestamps/deadline, last error and correlation identifiers.
- Each step and compensation is idempotent.
- Do not keep a DB transaction open across an external call.
- Distinguish `SUCCESS`, definitive `DECLINED/FAILED`, and `UNKNOWN` payment outcomes.
- `UNKNOWN` holds the reservation under a documented extended/reconciliation policy; it is not automatically released by the normal expiry worker.
- Compensation failures remain visible and retryable; do not swallow them.

## 7. Inventory and concurrency
- Start with one inventory row per event and a conditional atomic SQL update (`available_quantity >= requested_quantity`).
- Update inventory counters and create reservation in the same transaction.
- Use database constraints and integration tests to protect invariants.
- Expiry worker uses bounded batches and race-safe conditional state transitions; multiple workers must not release a reservation twice.
- Do not introduce inventory buckets, serialized event processing or table partitioning until benchmark evidence justifies it.
- Table partitioning alone does not split contention on one hot row.

## 8. Frontend conventions
- Use TypeScript strict mode and shared API types/contracts where practical.
- Use accessible labels, keyboard behavior and responsive layouts.
- Show `202 Accepted` as processing/queued, never as confirmed.
- Preserve the same idempotency key across a retry of the same user action.
- Model loading, empty, validation, 429, unavailable, queued, payment-unknown and terminal states explicitly.
- Display availability as indicative only; backend makes the final reservation decision.
- Do not implement inventory, payment or Saga business rules in the browser.

## 9. Resilience, cache and rate limiting
- Define request/dependency timeouts and an end-to-end time budget.
- Retries are bounded, jittered and limited to safe transient operations. Avoid nested retry multiplication.
- Circuit Breaker protects dependency capacity; an open circuit does not prove payment failed.
- Bulkheads use separate concurrency/resource budgets for read, booking, payment and notification paths.
- Token Bucket is admission control, not overselling protection. Multi-instance global limits need shared atomic state (e.g. Redis Lua), not per-process memory alone.
- Cache only display/read data. Use TTL jitter, coalescing and bounded stale fallback where justified.
- Redis outage must not bypass PostgreSQL inventory correctness.

## 10. Observability and security
- Use structured logs, metrics and distributed traces; propagate trace/correlation context across messages.
- Put bookingId/sagaId in logs/traces, not high-cardinality Prometheus labels.
- Track booking rate/outcomes, active holds, inventory invariant violations, Saga age/state, payment unknown, outbox lag, queue depth/age, consumer failures, DB lock wait/pool saturation and cache/rate-limit behavior.
- Never log credentials, access tokens, payment secrets or unnecessary personal data.
- Keep local secrets in ignored `.env` files; commit only `.env.example` with placeholders.

## 11. Testing and evidence
- Unit tests cover pure domain/state transition logic.
- Integration tests use real PostgreSQL/RabbitMQ/Redis via Testcontainers for locking, transactions and delivery semantics.
- Concurrency tests assert invariants, not only HTTP status codes.
- k6 measures load and latency; PostgreSQL/Prometheus instrumentation measures lock wait and connection-pool saturation.
- Chaos tests must verify recovery after dependency/process restoration, not just that failure occurred.
- Performance reports record environment, versions, configuration and raw outputs. Do not invent SLOs or capacity claims.

## 12. Task workflow
- One Task ID per implementation prompt.
- Read `AGENTS.md`, this file, `TODO.md`, roadmap and task spec first.
- Update only the selected task status in `TODO.md`.
- Record actual commands/results in the task's Verification record.
- Append factual implementation notes and explain-back questions to `docs/learning/LEARNING_LOG.md`.
- `[x] DONE` requires all acceptance criteria and verification evidence. If not run, do not mark Done.
