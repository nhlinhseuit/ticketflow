# State Machines

PLAN-001 defines business states and legal guards. These are conceptual rules, not implemented code or frozen API/schema contracts. PLAN-002/003 add diagrams and contracts. Omitted transitions are illegal; retries of completed operations return the durable result without repeating effects.

## Booking

| State | Meaning |
|---|---|
| QUEUED | Durable intent awaits processing; target async acceptance after QUEUE-001. No inventory promised. |
| RESERVING | Reservation attempt/result being processed; recovery/compensation may still be pending. |
| PAYMENT_PENDING | Hold protected; same payment operation pending or a definitive result being finalized. |
| PAYMENT_UNKNOWN | Payment observation ambiguous; reconciliation required, hold protected. |
| CONFIRMED | Payment success verified and inventory committed; tickets/notifications may be pending. |
| FAILED | Definitive failure; no hold remains and required compensation completed. |
| EXPIRED | Ordinary expiry won before payment protection; inventory returned. |

| From | To | Guard / durable work |
|---|---|---|
| New intent | QUEUED | Valid async request; booking, idempotency result and command Outbox commit before 202. |
| QUEUED | RESERVING | Deduplicated worker starts/resumes persisted workflow. Earlier direct flow starts here without claiming queue durability. |
| RESERVING | PAYMENT_PENDING | Hold acquired and durably protected before simulator invocation. |
| RESERVING | FAILED | Definitive rejection such as insufficient capacity or `SALE_WINDOW_CLOSED` at authoritative reservation time; no hold exists or required release completed. Payment never starts. |
| RESERVING | EXPIRED | Eligible HELD expiry won before protection; payment must not start. |
| PAYMENT_PENDING | PAYMENT_UNKNOWN | Timeout/lost response/ambiguous result; persist reference and recovery metadata. |
| PAYMENT_UNKNOWN | PAYMENT_PENDING | Same operation reconciled to pending or a definitive result ready for finalization. |
| PAYMENT_PENDING | CONFIRMED | Verified success and durable inventory commit; booking and BookingConfirmed Outbox persist together. |
| PAYMENT_PENDING | FAILED | Definitive decline/failure and completed release; booking and BookingFailed Outbox persist together. |

CONFIRMED, FAILED and EXPIRED are terminal in MVP. Transient failures stay in a nonterminal booking state with a persisted Saga step/attempt/error. Saga metadata distinguishes payment still pending, commit pending and compensation pending. A failed release must not mark a booking FAILED.

## Reservation

HELD, PAYMENT_PENDING and PAYMENT_UNKNOWN all contribute quantity to held inventory. COMMITTED contributes to sold. RELEASED/EXPIRED contribute neither. HELD remains held after its timestamp until a legal transition commits.

| From | To | Guard | Counter delta for quantity q |
|---|---|---|---|
| None | HELD | Positive q, authoritative available >= q, and Inventory-owned sale window open at PostgreSQL transaction time (`sale_starts_at <= now < sale_ends_at`), all in one conditional statement. Idempotent retry of an existing hold returns it without re-checking the window. | available -q, held +q |
| HELD | PAYMENT_PENDING | Conditional protection wins before expiry: persisted UTC now < expires_at; no payment started yet | None |
| HELD | EXPIRED | Conditional expiry wins with expires_at <= persisted UTC now | held -q, available +q |
| HELD | RELEASED | Definitive pre-payment workflow failure; no possible payment side effect | held -q, available +q |
| PAYMENT_PENDING | PAYMENT_UNKNOWN | Ambiguous payment observation persisted | None |
| PAYMENT_UNKNOWN | PAYMENT_PENDING | Same operation reconciled to pending or definitive outcome ready to finalize | None |
| PAYMENT_PENDING | COMMITTED | Verified payment success for this booking, identity and quantity | held -q, sold +q |
| PAYMENT_PENDING | RELEASED | Verified definitive payment failure; conditional/idempotent release | held -q, available +q |

Counter mutation, reservation insert/transition and its Outbox record (when messaging is introduced) share one Inventory transaction. Protection-versus-expiry is a conditional database race; only one wins. Payment must never start if protection loses. Protected holds remain protected past the original expiry timestamp. COMMITTED, RELEASED and EXPIRED are terminal: committed inventory cannot be released by MVP expiry/compensation, and released/expired inventory cannot later be committed.

### Sale window and queued bookings

A booking accepted with 202 while the window is open can still fail when its worker reserves after close: QUEUED -> RESERVING -> FAILED (`SALE_WINDOW_CLOSED`), no reservation row and no counter delta. A Booking API rejection before acceptance creates no booking state. The window gates only the None -> HELD transition. Later reservation transitions ignore it. See the [PRD sale window rule](../product/PRD.md#sale-window-rule).

## Payment knowledge versus actual simulator outcome

The workflow observation is distinct from the simulator's persisted actual state. A simulator may persist success while its response is lost and the workflow observes UNKNOWN.

| Workflow state | Meaning |
|---|---|
| NOT_STARTED | No invocation authorized yet. |
| PENDING | Stable operation in progress or scheduled under its idempotency key. |
| UNKNOWN | Observation ambiguous; actual operation may be pending, succeeded or declined. |
| SUCCEEDED | Authoritative simulator status verifies success. |
| DECLINED | Authoritative simulator status verifies definitive failure, with no later success for that operation. |

Legal observation transitions: NOT_STARTED -> PENDING after durable hold protection and payment identity persistence; PENDING -> SUCCEEDED / DECLINED / UNKNOWN; UNKNOWN -> PENDING / SUCCEEDED / DECLINED by reconciliation. Repeated UNKNOWN/status observations preserve state. SUCCEEDED and DECLINED are terminal; contradictory/stale observations cannot overwrite verified outcomes and require visible investigation.

Simulator scenario labels SUCCESS / DEFINITIVE_FAILURE mean SUCCEEDED / DECLINED here. DELAYED is behavior remaining PENDING until a result, not a terminal state. Missing record, transport error, open circuit or retry exhaustion alone is not definitive failure; query/resume the same idempotent operation under the protected workflow.

## Payment policy and recovery walkthrough

1. Persist payment identity and protect the hold before invoking payment outside transactions. Crash after protection but before invocation: query/resume the same operation, never create a fresh charge.
2. Success: verified SUCCEEDED leads to conditional inventory commit, then confirmation and its Outbox event. Crash after inventory commit: resume confirmation from the durable result; never release sold inventory.
3. Decline: verified DECLINED leads to conditional release, then failure and its Outbox event. Failed compensation remains persisted/visible/retryable until release completes.
4. Timeout/lost response: persist PAYMENT_UNKNOWN and preserve held quantity. Crash before UNKNOWN persistence: already protected PAYMENT_PENDING remains safe and the overdue Saga scanner reconciles it.
5. Persisted Saga/reconciliation workers (SAGA-002/REC-001) query the stable payment reference/key outside transactions, using bounded retries, attempts/next attempt/error/deadline metadata and conditional claims. Verified pending stays protected; success resumes commit; decline resumes release.
6. Deadline exceeded while unresolved: retain hold and alert/manual review. No synthetic decline, automatic expiry or replacement payment. Resume safe reconciliation after recovery. Availability may stay reduced until resolution; inventory cannot be resold for a possibly paid booking.

Owned module operations are individually atomic. Booking/reservation observations may lag between Saga steps; recovery must close gaps without announcing terminal outcomes early. No database transaction spans payment/network/broker waits. Configured hold/reconciliation durations and exact contracts belong to later tasks; safety does not depend on their numeric values.

## Ticket lifecycle

ISSUED means a ticket identifier/demo QR payload is durable for one ordinal of a confirmed booking. Ticket rows, subscriber Inbox and TicketIssued Outbox commit atomically. Confirmation and ticket readiness are separate states. Safe issuance retry cannot change confirmed inventory. VOIDED would require future cancellation/refund behavior and is outside MVP.

## Notification delivery lifecycle

| Transition | Guard / meaning |
|---|---|
| Intake -> PENDING | Intent/in-app record and Inbox commit before ACK. |
| PENDING / due RETRY_SCHEDULED -> SENDING | Dispatcher conditionally claims durable intent; SMTP occurs outside transaction. |
| SENDING -> SENT | SMTP accepted; persist result. Not proof of inbox receipt. |
| SENDING -> RETRY_SCHEDULED | Transient failure; persist bounded attempt and next time. |
| SENDING -> FAILED | Permanent failure or exhausted budget; operator visibility. |
| Abandoned SENDING -> RETRY_SCHEDULED | Recover stale dispatcher claim with same intent identity. |
| FAILED -> RETRY_SCHEDULED | Explicit operator recovery after cause is fixed; preserve deduplication identity. |

SENT is terminal for automatic dispatch. Crash after SMTP acceptance but before SENT may duplicate email on retry. In-app persistence is deduplicated; external email is not exactly once. Notification states never authorize booking/payment/inventory changes.
