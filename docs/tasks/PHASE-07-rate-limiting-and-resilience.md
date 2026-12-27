# Phase 7 — Rate Limiting & Resilience

**Phase:** Planned
**Rule:** This file is a plan, not evidence of completion. The root `TODO.md` is the only source of task status.

## Phase objective

Deliver the bounded outcomes listed by each task. Complete tasks in dependency order and verify each one before proceeding.

## Tasks

### RATE-001 — Implement distributed Token Bucket rate limiter with Redis Lua

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** INFRA-001, BE-001
- **Optional:** No

#### Business / technical context
A burst of requests can overwhelm the API before requests reach the booking queue.

#### Why this task exists
Token Bucket admits bursts within a configured capacity while limiting average request rate across API instances.

#### Learning objectives
Token Bucket; atomic Redis script; distributed quota; 429 and Retry-After.

#### Implementation scope
- Define limits per user, IP and optionally event/global scope.
- Use Redis Lua to atomically refill, consume and persist bucket state.
- Return 429 with Retry-After or equivalent retry guidance.
- Define Redis-unavailable policy explicitly (fail closed or bounded local fallback).
- Document fairness and shared-IP considerations.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Concurrent requests cannot spend the same token twice.
- Multiple API instances share one logical bucket.
- Tokens refill over time and burst capacity is bounded.
- Rate limiting does not replace inventory correctness.

#### Verification plan
- Unit-test bucket math with a controllable clock.
- Integration-test concurrent calls against Redis.
- Run two API instances and verify shared limit.
- Verify 429 response headers and metrics.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Redis Lua script
- rate limiter service/middleware and tests

#### Learning review — explain without AI
- Why is in-memory Token Bucket per instance insufficient for a global limit?
- Why does rate limiting not prevent overselling?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### RES-001 — Add explicit timeouts and bounded retry with exponential backoff/jitter

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** PAY-001, DLQ-001
- **Optional:** No

#### Business / technical context
Slow dependencies can consume threads/connections, while unbounded retries amplify outages.

#### Why this task exists
Deadlines and bounded retries protect resource budgets and make failure behavior predictable.

#### Learning objectives
Timeout budgets; retry classification; exponential backoff; jitter; cancellation propagation.

#### Implementation scope
- Define end-to-end booking processing deadline and per-dependency timeouts.
- Apply retry only to classified transient operations.
- Use bounded attempts, exponential backoff and jitter.
- Propagate CancellationToken/TimeProvider where appropriate.
- Use same idempotency key for safe retried payment operation.
- Avoid stacking multiple independent retry layers.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- No operation waits indefinitely.
- Retry count and total elapsed time are bounded.
- Permanent errors are not retried.
- Payment side effects are safe under retries.

#### Verification plan
- Test transient then success.
- Test permanent failure no retry.
- Test timeout/cancellation.
- Inspect retry logs/metrics and total time budget.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Timeout/retry policies
- dependency configuration and tests

#### Learning review — explain without AI
- How can nested retry policies multiply attempts?
- Why must retry be paired with idempotency?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### RES-002 — Add Circuit Breaker to payment dependency

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** RES-001, PAY-001
- **Optional:** No

#### Business / technical context
Repeated payment dependency failures can consume worker capacity and slow the whole system.

#### Why this task exists
Circuit Breaker stops repeated calls during outage and allows controlled recovery probes.

#### Learning objectives
Closed/open/half-open states; failure thresholds; recovery; fallback boundaries.

#### Implementation scope
- Configure Circuit Breaker around payment transport/dependency boundary.
- Expose breaker state and rejected-call metrics.
- When open, preserve Saga as pending/unknown according to payment certainty; do not mark payment failed automatically.
- Test half-open recovery.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Threshold opens circuit.
- Open circuit rejects/short-circuits calls during break period.
- Half-open probes can close breaker after recovery.
- Saga state remains truthful while breaker is open.

#### Verification plan
- Simulate repeated payment failures and inspect state transitions.
- Restore dependency and verify recovery.
- Verify booking does not incorrectly compensate unknown payment.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Circuit breaker policy
- metrics and failure tests

#### Learning review — explain without AI
- What does Circuit Breaker protect that Retry does not?
- Why does an open circuit not prove payment failed?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### RES-003 — Implement Bulkhead and Graceful Degradation policies

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** CACHE-002, RES-001
- **Optional:** No

#### Business / technical context
Read spikes or notification backlog must not consume all resources needed by booking writes.

#### Why this task exists
Isolation and explicit fallback policies prevent local failures from cascading through the product.

#### Learning objectives
Resource isolation; concurrency limits; fallback policy; dependency criticality.

#### Implementation scope
- Separate concurrency limits/connection budgets for read, booking, payment and notification work.
- Define behavior when Redis, RabbitMQ, payment or read projection is unavailable.
- Allow public event read fallback under bounded DB capacity.
- Keep notification failure from reversing confirmed booking.
- Pause/throttle new admissions when durable queue/outbox backlog crosses configured safety threshold.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Read workload cannot exhaust booking write pool.
- Notification outage does not fail confirmed booking.
- Redis outage has bounded fallback.
- RabbitMQ outage preserves committed outbox work.
- Payment outage does not misclassify unknown payment.

#### Verification plan
- Run read-heavy test while booking traffic continues.
- Stop Redis/RabbitMQ/notification worker one at a time.
- Verify expected fallback and metrics for each dependency.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Bulkhead limits
- failure policy table
- tests and operational notes

#### Learning review — explain without AI
- Which failures should degrade a feature vs reject booking admission?
- Why is fallback not always safe?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.
