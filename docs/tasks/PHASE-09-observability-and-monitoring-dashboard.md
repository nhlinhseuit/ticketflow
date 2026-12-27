# Phase 9 — Observability & Monitoring Dashboard

**Phase:** Planned
**Rule:** This file is a plan, not evidence of completion. The root `TODO.md` is the only source of task status.

## Phase objective

Deliver the bounded outcomes listed by each task. Complete tasks in dependency order and verify each one before proceeding.

## Tasks

### OBS-001 — Instrument API, workers and messaging with OpenTelemetry

- **Area:** Observability
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** BE-001, MSG-001
- **Optional:** No

#### Business / technical context
Without consistent telemetry, failures across HTTP, workers, database and RabbitMQ are difficult to trace.

#### Why this task exists
Observability makes architecture behavior measurable and debuggable.

#### Learning objectives
Structured logging; traces; metrics; trace context propagation; cardinality discipline.

#### Implementation scope
- Add OpenTelemetry for ASP.NET Core, HttpClient, runtime and relevant database/messaging boundaries.
- Propagate trace context and correlationId through message headers/envelopes.
- Add domain metrics for booking, reservation, Saga, outbox, queue and cache.
- Use structured logs with bookingId/sagaId as log properties, not metric labels.
- Avoid secrets, payment data and unnecessary PII in telemetry.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- A booking trace crosses API, worker and message consumer where supported.
- Logs can be correlated by trace/correlation ID.
- Core metrics are exported to collector/prometheus.
- High-cardinality identifiers are not metric labels.

#### Verification plan
- Generate a booking and inspect trace/log correlation.
- Verify custom counters/histograms change for success/failure.
- Check logs contain no secrets or payment-sensitive fields.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- OpenTelemetry instrumentation
- semantic metric definitions and logging conventions

#### Learning review — explain without AI
- What is the difference between logs, metrics and traces?
- Why should bookingId not be a Prometheus label?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### OBS-002 — Build Grafana dashboards for system, booking, Saga, messaging and database

- **Area:** Observability
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** OBS-001, INFRA-001
- **Optional:** No

#### Business / technical context
The project needs one operational view to explain system health and bottlenecks.

#### Why this task exists
A dashboard turns patterns into observable behavior and supplies evidence for CV claims.

#### Learning objectives
RED metrics; queue lag; outbox age; Saga workflow metrics; database lock/contention panels.

#### Implementation scope
- Configure Prometheus scrape and Grafana provisioning.
- Create System Overview dashboard.
- Create Booking & Inventory dashboard with overselling violations target zero.
- Create Saga dashboard with state counts, age and stuck work.
- Create Messaging/Outbox dashboard with queue depth, oldest message age, redelivery and outbox lag.
- Create Database/Redis dashboard with pool, lock wait, query and cache metrics.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Dashboards load from clean Docker Compose setup.
- Panels use real application metrics, not fabricated data.
- A test booking moves relevant panels.
- Overselling invariant metric is visible and alertable.

#### Verification plan
- Start stack and generate traffic.
- Verify panel queries return non-empty data.
- Trigger one known error and confirm corresponding panel changes.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Grafana dashboard JSON/provisioning and metric panel catalog

#### Learning review — explain without AI
- Which panel reveals queue backlog vs database contention?
- How would you distinguish high traffic from a stuck worker?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### OBS-003 — Add alert rules and operational runbooks

- **Area:** Observability
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** OBS-002, REC-001
- **Optional:** No

#### Business / technical context
Metrics are only useful operationally if abnormal states trigger a clear investigation path.

#### Why this task exists
Alerts and runbooks demonstrate operational ownership, not just dashboard construction.

#### Learning objectives
Alert thresholds; severity; actionable alerts; incident triage; recovery runbooks.

#### Implementation scope
- Define alerts for inventory invariant violation, stuck Saga, payment unknown deadline, DLQ growth, outbox lag, queue growth, DB pool saturation and API latency SLO.
- Choose thresholds from measured baseline and document that they are local demo thresholds unless validated under load.
- Write runbooks with symptom, impact, diagnosis queries/dashboard, safe remediation and escalation.
- Avoid alert spam and duplicate alerts.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Critical alerts have actionable runbooks.
- A simulated failure fires expected alert.
- Threshold rationale is documented.
- No alert claims a business failure from an ambiguous signal.

#### Verification plan
- Trigger test alert conditions.
- Follow each critical runbook in a local failure exercise.
- Verify recovery clears alert.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Alert rules
- runbooks and operational verification notes

#### Learning review — explain without AI
- Why should a stuck Saga alert not automatically mark it failed?
- What makes an alert actionable?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.
