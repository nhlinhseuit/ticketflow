# Phase 6 — CQRS Read Model & Redis Caching

**Phase:** Planned
**Rule:** This file is a plan, not evidence of completion. The root `TODO.md` is the only source of task status.

## Phase objective

Deliver the bounded outcomes listed by each task. Complete tasks in dependency order and verify each one before proceeding.

## Tasks

### READ-001 — Implement CQRS read projections from domain events

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** MSG-001, INBOX-001, BKG-001, EVT-001, TICKET-001
- **Optional:** No

#### Business / technical context
Event and booking queries should not require reading every write-side table or sharing write transaction paths.

#### Why this task exists
A projection creates a query-optimized view and teaches eventual consistency explicitly.

#### Learning objectives
CQRS; projection consumers; eventual consistency; projection rebuild/idempotency.

#### Implementation scope
- Create event and booking read-model tables owned by Read module.
- Implement `readmodel.queue` as an independent subscriber bound to the domain-event topic exchange; consume EventPublished, BookingConfirmed, BookingFailed, ReservationExpired and TicketIssued (plus any approved status events).
- Update event, booking and issued-ticket projections idempotently.
- Do not share `readmodel.queue` with Notification or Ticket Issuance consumers. Each subscriber receives its own broker copy and owns its own Inbox/deduplication state.
- Update projections idempotently using message identity/version.
- Expose read endpoints backed by projections.
- Document read-model lag and rebuild strategy.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Projection updates are idempotent.
- Read API reflects events after consumer processing.
- Read API never becomes authoritative for reservation decisions.
- Projection lag is measurable.
- A single `BookingConfirmed` event routed by Pub/Sub reaches Read Model independently even when Notification or Ticket Issuance consumers are paused.
- `TicketIssued` updates the read-side ticket projection without the Read Model querying Ticket module tables directly.

#### Verification plan
- Publish domain event and verify projection row/API updates.
- Redeliver event and verify no duplicate counts.
- Pause projection worker and verify lag grows then recovers while notification and ticket issuance queues continue independently.
- Publish `TicketIssued` and verify ticket projection becomes visible after consumer processing.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Read-model schema
- projection consumers and query endpoints

#### Learning review — explain without AI
- Why is CQRS more than adding Redis?
- Which booking data may be eventually consistent?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### CACHE-001 — Implement Redis Cache-Aside for public event reads

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** READ-001, INFRA-001
- **Optional:** No

#### Business / technical context
Public event listing/detail reads may be frequent and can load PostgreSQL unnecessarily.

#### Why this task exists
Cache-Aside reduces read latency and database load without moving authority away from PostgreSQL.

#### Learning objectives
Cache-Aside; cache keys; TTL; invalidation; serialization; source-of-truth boundaries.

#### Implementation scope
- Cache event listing/detail read models in Redis.
- On miss, query read database, populate cache and return data.
- Invalidate/update relevant keys after projection updates or use bounded TTL strategy.
- Do not read Redis for authoritative inventory reservation.
- Add cache hit/miss metrics.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Cache hit avoids read DB query.
- Cache miss populates cache.
- Event updates eventually refresh/invalidate cache.
- Redis failure follows documented fallback policy.

#### Verification plan
- Integration test hit/miss and invalidation.
- Stop Redis and verify read fallback does not break booking correctness.
- Compare DB query count with cache enabled/disabled.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Cache abstraction
- Redis implementation
- key policy and tests

#### Learning review — explain without AI
- Why is cache-aside a read optimization, not a consistency guarantee?
- Why must reservation bypass cached availability?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### CACHE-002 — Protect cache from stampede with TTL jitter, coalescing and stale fallback

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** CACHE-001
- **Optional:** No

#### Business / technical context
When a popular key expires, many concurrent requests can query PostgreSQL at once.

#### Why this task exists
Stampede protection reduces synchronized load and improves graceful read behavior.

#### Learning objectives
TTL jitter; single-flight; distributed coordination; stale-while-revalidate; bounded fallback.

#### Implementation scope
- Add TTL jitter to popular event keys.
- Implement per-key in-process coalescing and decide whether cross-instance distributed coordination is necessary.
- Store stale copy or stale metadata with a bounded stale window.
- Refresh cache in background where safe.
- Limit database fallback concurrency when Redis is unavailable.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Concurrent cache misses for one key cause bounded refreshes rather than one query per request.
- Jitter spreads expiration times.
- Stale response is only used for public display data within configured max age.
- No stale value is used for booking authorization.

#### Verification plan
- Expire one hot key and send concurrent requests; count DB refreshes.
- Compare with coalescing disabled.
- Stop Redis and verify fallback concurrency cap.
- Verify stale age cutoff.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Stampede protection
- stale policy and benchmark comparison

#### Learning review — explain without AI
- What is the difference between TTL jitter and coalescing?
- Why is stale data acceptable for event display but not for inventory writes?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.
