# TicketFlow Message Topology

## 1. Two different messaging patterns

TicketFlow uses RabbitMQ for two distinct purposes. Do not mix their semantics.

### A. Command work distribution

- Exchange: `ticketflow.commands` (direct/topic; exact type recorded by MSG-001).
- Queue: `booking.commands`.
- Consumer group: multiple Booking Command Worker instances compete for messages from this one queue.
- Purpose: each booking command should be processed by one competing worker at a time, subject to redelivery/idempotency.

### B. Domain-event Pub/Sub

- Exchange: `ticketflow.domain-events` (topic).
- A domain event is a fact that has already happened.
- Each independent subscriber has its own durable queue and binding. RabbitMQ copies the publication to each matching queue; consumers within one queue compete with each other.

## 2. Subscriber queues

| Queue | Subscriber | Binding keys | Purpose | First implementation task |
|---|---|---|---|---|
| `ticket-issuance.queue` | Ticket Issuance Worker | `booking.confirmed.v1` | Create ticket records and emit TicketIssued | TICKET-001 |
| `notification.queue` | Notification Worker | `booking.confirmed.v1`, `booking.failed.v1`, `reservation.expired.v1`, `ticket.issued.v1` | In-app and email notifications | NOTIF-001 |
| `readmodel.queue` | Read Projection Worker | `booking.confirmed.v1`, `booking.failed.v1`, `reservation.expired.v1`, `ticket.issued.v1`, approved event update keys | Read-side projections | READ-001 |

The binding keys are the proposed v1 convention; PLAN-003/MSG-001 must validate and freeze the exact event schema/routing names. If a cancellation feature is later approved, add `booking.cancelled.v1` through an ADR/task update rather than inventing an event without business behavior.

## 3. Important fan-out examples

### BookingConfirmed

One publication must be copied to all three queues:

```text
                    ticketflow.domain-events
                          (topic)
                              |
                     BookingConfirmed
                              |
              +---------------+---------------+
              |               |               |
              v               v               v
     ticket-issuance     notification      readmodel
         .queue             .queue           .queue
              |               |               |
              v               v               v
       Ticket Issuance    Notification     Read Projection
          Worker            Worker            Worker
```

The three consumers do not compete for one message. Each receives its own copy and can be scaled independently.

### TicketIssued

Ticket Issuance publishes `TicketIssued` only after ticket records commit. The event fans out to Notification and Read Model. It must not route back to Ticket Issuance.

```text
Ticket Issuance transaction
  - insert tickets
  - insert inbox record
  - insert TicketIssued outbox event
             | COMMIT
             v
         Outbox Relay
             v
  ticketflow.domain-events
        /           \
       v             v
notification.queue  readmodel.queue
```

## 4. Consumer guarantees

Each subscriber owns its own Inbox/deduplication scope. The same `messageId` may be processed once by each distinct subscriber; uniqueness is `(consumer_name, message_id)` or an equivalent subscriber-specific key.

- Read Model: update projection idempotently.
- Ticket Issuance: insert exactly `booking.quantity` ticket rows; protect with unique `(booking_id, ticket_ordinal)` and Inbox transaction.
- Notification: create one delivery intent per message/channel/recipient; persist before ACK. External email remains at-least-once in the SMTP crash-after-send window.

ACK only after the subscriber's durable database transaction commits. A failed subscriber queue must not prevent other queues from receiving/persisting their own copies.

## 5. Retry and DLQ

Each queue gets its own retry/DLQ routing and observable backlog. Retry transient failures with bounded attempts and backoff/jitter. Permanent poison messages reach DLQ. Replay is an operator action after fixing the cause and remains idempotent. Do not use infinite immediate requeue.

## 6. Verification scenarios

1. Publish one `BookingConfirmed`; assert one message becomes available in each of the three subscriber queues.
2. Pause Notification consumer; publish `BookingConfirmed`; assert Ticket Issuance and Read Model queues still receive their copies.
3. Consume `BookingConfirmed` in Ticket Issuance; assert tickets and one `TicketIssued` Outbox event are committed atomically.
4. Publish `TicketIssued`; assert Notification and Read Model queues receive it and Ticket Issuance does not.
5. Redeliver a message to one subscriber; assert that subscriber has one side effect, while other subscribers independently process their own copy.
6. Exhaust retry for one subscriber; verify only its DLQ receives the poison message and other subscriber queues continue processing.
