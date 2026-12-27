# Test Strategy

## Test layers
1. Unit: domain rules, state transitions, token-bucket math, retry classification.
2. Integration: PostgreSQL transactions/locking, RabbitMQ confirms/ACK/redelivery, Redis Lua behavior using Testcontainers.
3. API: ASP.NET Core endpoint behavior and status codes.
4. Contract: API and versioned message envelopes.
5. Concurrency: inventory invariant and duplicate idempotency requests.
6. Load: k6 baseline, stress, spike, soak and worker scaling.
7. Chaos/fault: Toxiproxy and container/process interruption.
8. Browser: booking user journey, asynchronous status, ticket view and notification states.
9. Pub/Sub fan-out: verify separate durable queues receive independent copies and one subscriber outage does not block others.
10. Ticket issuance: verify exactly one ticket per confirmed quantity under duplicate delivery/crash windows.
11. Notification delivery: verify persisted delivery intents, Mailpit email receipt, bounded retry and documented SMTP duplicate window.

## Critical correctness scenario
- Event capacity: 100 tickets.
- Concurrent booking attempts: target up to 5,000.
- Correctness assertion: active held + sold never exceeds 100; counters remain non-negative and sum to total.
- The VU target is not a hardware-independent capacity promise. Increase progressively and record environment.

## Required failure windows
- DB commit before publish (RabbitMQ unavailable).
- Broker confirm before Outbox published marker (relay crash; duplicate publish).
- Consumer DB commit before ACK (consumer crash; redelivery).
- Payment actually succeeds but response is lost.
- Expiry worker races with Saga commit.
- Redis key expires under concurrent reads.
- Payment dependency remains unavailable and Circuit Breaker opens.
- Worker shutdown/restart with pending work.
- One `BookingConfirmed` publication fans out to Ticket Issuance, Notification and Read Model queues.
- Ticket Issuance commits ticket rows + Inbox + TicketIssued Outbox, then crashes before ACK.
- Notification SMTP accepts an email but process crashes before marking SENT (document possible duplicate; do not claim exactly-once).

## Evidence format
For each test run record:
- Date and git commit/hash if available.
- OS/CPU/RAM, runtime and package versions.
- PostgreSQL/RabbitMQ/Redis versions and relevant config.
- Scenario configuration and duration.
- Commands executed and exit codes.
- p50/p95/p99, throughput, error rate, queue lag and relevant DB metrics.
- Correctness assertion results.
- Known limitations and interpretation.

Never claim performance capacity from a test without recording test setup and load-generator limitations.
