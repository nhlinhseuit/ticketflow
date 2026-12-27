# Phase 10 — Automated Verification, Load & Chaos Testing

**Phase:** Planned
**Rule:** This file is a plan, not evidence of completion. The root `TODO.md` is the only source of task status.

## Phase objective

Deliver the bounded outcomes listed by each task. Complete tasks in dependency order and verify each one before proceeding.

## Tasks

### TEST-001 — Build integration test infrastructure with Testcontainers

- **Area:** Testing
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** BE-001, INFRA-001
- **Optional:** No

#### Business / technical context
Tests that depend on a developer's manually running database or broker are hard to reproduce.

#### Why this task exists
Real dependency integration tests catch SQL, transaction and broker behavior that mocks cannot validate.

#### Learning objectives
Testcontainers; fixture lifecycle; deterministic test data; isolation and cleanup.

#### Implementation scope
- Add Testcontainers for PostgreSQL, RabbitMQ and Redis as required by test suite.
- Create reusable fixtures and isolated database setup/migrations.
- Separate unit, integration, architecture and end-to-end tests.
- Keep tests deterministic and bounded.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Integration tests run from clean checkout with Docker available.
- Containers are cleaned up after tests.
- Tests do not depend on developer local service state.
- Test names identify the invariant or failure scenario.

#### Verification plan
- dotnet test relevant integration project.
- Run tests twice to check state leakage.
- Run with local dependencies stopped to confirm Testcontainers supplies them.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Testcontainers fixtures
- test projects and test commands

#### Learning review — explain without AI
- What should be mocked vs run as a real container?
- Why are real PostgreSQL tests essential for locking?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### TEST-002 — Automate overselling, idempotency and reservation race tests

- **Area:** Testing
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** INV-001, BKG-001, EXP-001, TEST-001
- **Optional:** No

#### Business / technical context
Critical correctness claims must be repeatable and automatically checked.

#### Why this task exists
A benchmark without invariant assertions can report fast but incorrect behavior.

#### Learning objectives
Concurrency testing; invariant checking; race reproduction; deterministic clocks.

#### Implementation scope
- Create concurrency integration test for 5,000 booking attempts against capacity 100 (configurable lower test profile for CI).
- Assert successful active holds plus sold quantity never exceeds total.
- Assert inventory counters are non-negative and sum to total.
- Test duplicate idempotency keys and expiry-vs-commit races.
- Record runtime/environment separately from correctness result.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- The 5,000/100 scenario never oversells.
- The invariant query passes after every run.
- Duplicate booking side effects are absent.
- Race test is repeatable and not based on sleeps alone.

#### Verification plan
- dotnet test concurrency test project.
- Run full 5,000 virtual-request scenario in an explicit performance profile.
- Save output and environment metadata in docs/test-reports.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Automated correctness suite and overselling evidence

#### Learning review — explain without AI
- What is the difference between correctness assertion and performance SLO?
- Why avoid fixed sleeps in concurrency tests?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### TEST-003 — Create k6 baseline, stress, spike, soak and worker-scaling suites

- **Area:** Testing
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** QUEUE-002, OBS-002, TEST-001
- **Optional:** No

#### Business / technical context
The system needs measured evidence about latency, throughput and queue behavior under load.

#### Why this task exists
Load testing identifies bottlenecks and provides a baseline for comparing optimizations.

#### Learning objectives
k6 scenarios; VUs; arrival rate; p95/p99; throughput; system-under-test controls.

#### Implementation scope
- Create k6 scripts for event reads and booking submission.
- Add baseline, stress, spike and soak scenarios.
- Add 1/2/4 worker comparison scenario.
- Record SUT resources, versions, data capacity, VUs and test duration.
- Separate load-generator limits from application limits.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Scripts are repeatable and parameterized.
- Results include p50/p95/p99, request rate and error rate.
- Booking result assertions check correctness, not only HTTP status.
- Worker scaling report includes queue lag and database metrics.

#### Verification plan
- Run smoke profile locally.
- Run progressively higher load; do not jump immediately to 5,000 VUs.
- Save raw summary and environment metadata.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- k6 scripts
- thresholds
- test instructions and baseline report

#### Learning review — explain without AI
- Why can throughput plateau while latency rises?
- How can the load generator itself become the bottleneck?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### TEST-004 — Run fault-injection and recovery tests

- **Area:** Testing
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** OUT-002, SAGA-002, DLQ-001, RES-003, OBS-003
- **Optional:** No

#### Business / technical context
A reliable architecture must be tested under dependency failures, not only happy paths.

#### Why this task exists
Controlled failure injection reveals whether durable state and recovery design work.

#### Learning objectives
Chaos testing; failure windows; recovery verification; graceful shutdown.

#### Implementation scope
- Use Toxiproxy or controlled container stops to simulate latency, disconnects and broker/database unavailability.
- Kill relay after publish confirm, consumer after commit before ACK, and Saga worker mid-step.
- Test Redis outage, payment timeout, notification backlog and RabbitMQ outage.
- Restore dependencies and verify backlog/reconciliation recovers.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Every failure scenario has an expected durable state.
- No accepted booking/event is silently lost.
- Duplicate deliveries do not duplicate side effects.
- Recovery completes or raises an actionable alert.

#### Verification plan
- Execute each runbook failure scenario.
- Capture trace IDs, logs, metrics and database state before/after.
- Repeat key tests to check deterministic recovery.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Chaos test scripts
- failure matrix and recovery evidence

#### Learning review — explain without AI
- Which failure boundaries did you inject?
- What evidence proves recovery rather than just process restart?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### TEST-005 — Publish benchmark report and inventory contention comparison

- **Area:** Testing
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** INV-001, TEST-002, TEST-003, OBS-002
- **Optional:** No

#### Business / technical context
The initial single-row-per-event design may become a hot row, but optimization should follow evidence.

#### Why this task exists
Benchmarking demonstrates engineering judgment and prevents premature complexity.

#### Learning objectives
Hot-row contention; lock wait; transaction latency; connection saturation; trade-off analysis.

#### Implementation scope
- Benchmark single-row baseline at several concurrency levels.
- Collect PostgreSQL lock wait, transaction latency, throughput and pool saturation.
- Only if evidence warrants, prototype inventory buckets or serialized per-event processing in a separate branch/experimental mode.
- Compare correctness, p95/p99, throughput, fragmentation/fairness and operational complexity.
- Do not introduce table partitioning as a supposed hot-row fix; partitioning alone does not split one hot row.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Baseline report is reproducible.
- All candidate designs pass same correctness invariant.
- Any optimization includes measured before/after evidence and trade-offs.
- Production path only changes after ADR approval.

#### Verification plan
- Run same k6/load profile for baseline and experiment.
- Query PostgreSQL lock waits and pool metrics.
- Document workload, machine, DB config and confidence limits.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- docs/test-reports/inventory-contention-benchmark.md and optional prototype

#### Learning review — explain without AI
- Why can table partitioning fail to fix a hot row?
- What trade-off does inventory bucketing introduce?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.
