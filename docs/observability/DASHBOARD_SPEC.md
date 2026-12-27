# Observability Dashboard Specification

## Stack
OpenTelemetry SDK/Collector → Prometheus (metrics), Tempo (traces), structured logs → Grafana.

## Dashboard 1: System Overview
- HTTP request rate, error rate and p50/p95/p99 latency.
- API and worker health.
- CPU/memory/process metrics.
- Database active/idle/waiting connections.
- RabbitMQ and Redis health.

## Dashboard 2: Booking & Inventory
- Booking requests/sec and terminal outcomes.
- Queued/reserving/payment-pending/payment-unknown counts.
- Active reservations, available/held/sold quantities.
- Inventory invariant violations (target zero).
- Reservation/booking latency.

## Dashboard 3: Saga
- Active/completed/failed/stuck Saga counts.
- Age by current step.
- Compensation attempts/failures.
- Payment unknown count and age.
- Reconciliation attempts and outcomes.

## Dashboard 4: Messaging & Outbox
- Queue depth and oldest message age.
- Publish/consume rates.
- Unacked and redelivered messages.
- DLQ count by subscriber queue.
- Per-subscriber queue depth/oldest message age/consume rate for `ticket-issuance.queue`, `notification.queue` and `readmodel.queue`.
- Ticket issuance success/failure/pending count and ticket issuance latency.
- Notification intents by channel/status, SMTP attempts/failures and oldest pending delivery age.
- Pending outbox count, oldest unpublished age and publish failure rate.

## Dashboard 5: Database & Concurrency
- Transaction latency.
- PostgreSQL lock waits and deadlocks.
- Active connections, pool waiters and acquisition latency.
- Inventory update throughput.
- Slow query indicators.

## Dashboard 6: Redis & Cache
- Hit/miss ratio, latency and errors.
- Cache refresh/coalescing counts.
- Stale fallback count/age.
- Rate-limit allowed/rejected requests.

## Alert principles
- Critical: inventory invariant violation.
- High: ticket issuance backlog/age exceeds configured demo threshold; notification delivery backlog exceeds configured threshold.
- High: payment unknown past deadline, stuck Saga, compensation failure, DLQ arrivals, old Outbox event, sustained queue growth, DB pool saturation, API SLO breach.
- Medium: Redis unavailable or cache hit ratio drop when fallback is healthy.
- Thresholds must be tuned from measured baseline; sample local thresholds must be labelled as demo-only.

## Cardinality/security
Put bookingId, sagaId and traceId in logs/traces. Do not use them as Prometheus labels. Never log credentials, tokens or sensitive payment fields.
