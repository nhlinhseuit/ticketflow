# TicketFlow Implementation Roadmap

This is the dependency/phase plan. It does **not** track task status; `TODO.md` is the only status source.

## Execution principles
- Follow the phase order unless a task explicitly has no dependency and the human approves parallel work.
- Complete one task at a time.
- Keep the first deployment a modular monolith (API host + Worker host; modules in-process).
- Add basic health checks and diagnostic logs with the first API/worker tasks; Phase 09 completes end-to-end OpenTelemetry instrumentation, dashboards and alerts.
- Do not optimize the inventory hot row before measuring it.

## Phase sequence

| Phase | Outcome | Main dependencies | Exit gate |
|---|---|---|---|
| 00 Product & Architecture | Requirements, invariants, diagrams, contracts, ADRs | None | Human approves baseline design |
| 01 Monorepo & Developer Foundation | Next.js app, .NET 10 API/Worker solution, local dependencies, CI | Phase 00 | Clean build and repeatable local startup |
| 02 Core Domain & Inventory | Event APIs, atomic reservation, booking idempotency, expiry worker | Phase 01 | 5,000 attempts / 100 capacity correctness test passes (load profile may run later) |
| 03 Reliable Messaging | Versioned envelopes, Outbox relay, Inbox/dedupe | Phase 02 | Broker outage and duplicate-delivery tests pass |
| 04 Payment & Saga | Payment simulator, persisted orchestrator, compensation, reconciliation | Phase 03 | Success, decline, unknown and recovery paths pass |
| 05 Queue, Ticket Issuance, Notifications & DLQ | 202 acceptance, load leveling, three independent Pub/Sub subscribers, ticket issuance, email/in-app delivery, bounded retry/DLQ | Phase 04 | Fan-out, issuance, notifications and queue recovery are verified |
| 06 CQRS & Cache | Independent Read Model subscriber for booking and TicketIssued events, Redis cache-aside, stampede protection | Phase 03/05 | Read model lag/cache behavior is measurable and safe |
| 07 Resilience | Token Bucket, timeout/retry/jitter, circuit breaker, bulkhead/degradation | Phase 05/06 | Dependency failure policies verified |
| 08 Frontend Experience | Event browsing, async booking UX, history and status states | Phase 01/02/05 | User can complete and inspect booking flow |
| 09 Observability | OpenTelemetry, Grafana dashboards, alerts, runbooks | Incremental; finalize after phases 02–08 | Critical workflows and failure modes observable end-to-end |
| 10 Testing & Evidence | Testcontainers, concurrency, k6, chaos, benchmark reports | Relevant features from phases 02–09 | Reproducible evidence and documented limitations |
| 11 Architecture Evolution (optional) | Evidence-based extraction of Inventory/Payment | Phase 10 + ADR approval | Extracted boundary preserves invariants and is justified by evidence |

## Critical path

`PLAN-001 → PLAN-002 → PLAN-003 → REPO-001 → BE-001/FE-001/INFRA-001 → DB-001 → EVT-001 → INV-001 → BKG-001 → EXP-001 → OUT-001 → OUT-002 → INBOX-001 → PAY-001 → SAGA-001 → SAGA-002 → REC-001 → QUEUE-001 → QUEUE-002 → TICKET-001 → NOTIF-001 → DLQ-001`

Read/cache, resilience, UI and observability tasks can overlap only when their listed dependencies are complete. Their status remains in `TODO.md`.

## Architecture guardrails

1. PostgreSQL is the source of truth for inventory, booking, payment and Saga state.
2. The baseline inventory design is one row per event with atomic conditional update. This is intentionally simple and correct.
3. Outbox gives atomic persistence of business state + event record, not exactly-once broker delivery.
4. Inbox side effect + deduplication record share one transaction; ACK after commit.
5. Saga state is persisted; timeout is not payment failure.
6. Redis cache values never authorize a ticket reservation.
7. Queue load leveling protects the system but does not replace DB concurrency control.
8. Microservice extraction is optional and requires measured justification.

## Domain-event subscriber topology

The Phase 3 `MSG-001` task defines separate command and domain-event paths. The command path uses `booking.commands` for competing Booking Command Workers. Domain events use a topic exchange and three independent durable subscriber queues:

- `ticket-issuance.queue` → Ticket Issuance Worker (Phase 5).
- `notification.queue` → Notification Worker/intake (Phase 5).
- `readmodel.queue` → Read Projection Worker (Phase 6).

A single `BookingConfirmed` event is copied by broker routing to all three queues. The consumers do not compete with one another; each has its own Inbox, retry/DLQ behavior and failure isolation. Ticket Issuance creates ticket records and publishes `TicketIssued`, which is independently consumed by Notification and Read Model. See `docs/architecture/MESSAGE_TOPOLOGY.md`.
