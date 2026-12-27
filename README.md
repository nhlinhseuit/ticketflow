# TicketFlow

**TicketFlow** is an educational high-concurrency flash-sale / ticket-booking system. It is designed to practice system design through observable correctness, failure handling and measured performance—not just to assemble technologies.

## Current repository state

This repository package is a **planning and execution harness**, not a completed application. It contains project conventions, architecture baseline, phase/task specifications, a single backlog and reusable Codex prompts. The Next.js and .NET application code is intentionally created incrementally through the tasks.

## Stack direction

- Frontend: Next.js + TypeScript.
- Backend: C# / ASP.NET Core on .NET 10 LTS.
- Persistence: PostgreSQL (authoritative inventory/booking/payment/workflow state).
- Messaging: RabbitMQ with explicit Outbox/Inbox, command work queues and domain-event Pub/Sub fan-out to Read Model, Notification and Ticket Issuance subscribers.
- Cache/coordination: Redis + StackExchange.Redis.
- Resilience: .NET resilience libraries / Polly where appropriate.
- Observability: OpenTelemetry + Prometheus + Grafana + Tempo.
- Email development/testing: Mailpit SMTP sink (no real email provider required).
- Tests: xUnit, Testcontainers for .NET, k6 and Toxiproxy.

Library choices must be verified for current compatibility and licensing during the relevant setup task. Core learning patterns (Outbox, Inbox, Saga state transitions, atomic inventory) should remain visible in application code; do not hide them behind a framework without an ADR and a clear learning reason.

## Read these first

1. `AGENTS.md` — Codex execution instructions.
2. `CONVENTIONS.md` — durable engineering conventions.
3. `TODO.md` — single source of task status.
4. `docs/implementation/ROADMAP.md` — phase order and dependencies.
5. `docs/product/PRD.md` and `docs/architecture/` — system behavior, invariants and technology choices.
6. `docs/architecture/PATTERN_COVERAGE.md` and `docs/architecture/MESSAGE_TOPOLOGY.md` when reviewing architecture/messaging.
7. The task-specific file linked by a Task ID in `TODO.md`.

## How to work with Codex

1. Open the repository in Codex.
2. Paste the reusable prompt from `prompts/IMPLEMENT_ONE_TASK.md`.
3. Replace `<TASK-ID>` with exactly one task from `TODO.md` (start with `PLAN-001`).
4. Review the preflight summary and implementation diff.
5. Require tests and evidence before a task can be marked `[x]`.
6. Codex must update the selected task in `TODO.md`, its task verification record and `docs/learning/LEARNING_LOG.md` before stopping.

Do not ask Codex to implement an entire phase or the whole system in one prompt.

## Local development

Commands will be finalized by `DEV-001` after the solution and package manifests exist. Until then, do not assume `npm`, `dotnet` or Docker commands have been configured in this repository.

## Project success criteria

The key correctness scenario is 5,000 concurrent booking attempts against 100 available tickets. The system must never oversell. This is a test target, not a promise that any specific laptop can sustain 5,000 virtual users. Results must record the test environment.

Other core outcomes include idempotent booking, persisted Saga recovery, safe payment-unknown reconciliation, Outbox/Inbox reliability, three independent domain-event subscribers (Ticket Issuance, Notification, Read Model), observable queue lag and graceful degradation.
# ticketflow
