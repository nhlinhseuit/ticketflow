# Technology Choices and Learning Boundaries

These are the proposed defaults for the first implementation. PLAN-003 should validate current compatibility, package versions and licensing and record accepted choices in ADRs before adding packages. Do not silently substitute a framework.

| Concern | Proposed technology | Reason / boundary |
|---|---|---|
| Frontend | Next.js + TypeScript | User-facing event and booking experience. Frontend never owns inventory correctness. |
| Backend | ASP.NET Core on .NET 10 LTS | Stable long-term support target for the learning project. |
| Persistence | PostgreSQL + EF Core + Npgsql | Relational source of truth, migrations and transactional state. |
| Critical SQL | Npgsql or Dapper | Make conditional atomic inventory updates, row locks and SKIP LOCKED explicit. |
| Messaging transport | RabbitMQ.Client | Learn exchanges, queues, publisher confirms, manual ACK, prefetch and redelivery directly. |
| Outbox / Inbox | Explicit application implementation | Keep transaction boundaries, publish-confirm crash window and deduplication visible for learning. |
| Saga | Explicit persisted state machine | Keep state transitions, compensation, timeout and recovery visible rather than hidden behind orchestration framework conventions. |
| Cache / shared rate-limit state | Redis + StackExchange.Redis | Cache-aside and atomic Lua token-bucket operations across API instances. |
| HTTP resilience | Microsoft.Extensions.Http.Resilience (Polly-based) | Reusable timeout/retry/circuit-breaker pipelines for outbound HTTP calls. Business-specific payment reconciliation remains application-owned. |
| Background processing | .NET Worker Service / BackgroundService | Outbox relay, expiry, reconciliation, projection and message consumers. |
| Email development/test sink | Mailpit | Local SMTP sink for verifying email templates and dispatch without real credentials/provider. Added with NOTIF-001, not required in the initial infra bootstrap. |
| Telemetry | OpenTelemetry .NET | Consistent traces, metrics and logs across API and workers. |
| Metrics / traces UI | Prometheus + Grafana + Tempo | Dashboards, metric queries and trace inspection. |
| Unit/integration tests | xUnit + Testcontainers for .NET | Real PostgreSQL, RabbitMQ and Redis behavior in reproducible tests. |
| Load / fault | k6 + Toxiproxy | Measure load and inject network faults. |

## Why not add MassTransit/Wolverine immediately?

They are valid messaging/orchestration frameworks, but the first learning pass should expose the mechanics the project is meant to teach: an Outbox row committed with business data, relay claim/publish/confirm/mark, duplicate delivery after a crash window, Inbox deduplication, manual ACK, persisted Saga transitions and compensation. Using a framework is not forbidden; it requires an ADR explaining which mechanics remain visible, which are delegated, and how each guarantee is verified.

## Important qualification

Using RabbitMQ.Client directly increases implementation responsibility. It is intentionally chosen for learning, not because handwritten transport code is inherently better for production. Keep a narrow messaging adapter so a framework or managed broker can be evaluated later without rewriting domain logic.
