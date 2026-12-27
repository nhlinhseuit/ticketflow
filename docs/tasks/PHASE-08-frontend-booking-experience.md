# Phase 8 — Frontend Booking Experience

**Phase:** Planned
**Rule:** This file is a plan, not evidence of completion. The root `TODO.md` is the only source of task status.

## Phase objective

Deliver the bounded outcomes listed by each task. Complete tasks in dependency order and verify each one before proceeding.

## Tasks

### UI-001 — Build event listing and event detail UI

- **Area:** UI
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** FE-001, EVT-001
- **Optional:** No

#### Business / technical context
Users need a clear way to find an event and see public ticket information.

#### Why this task exists
This is the first user-facing vertical slice and provides the read traffic for cache experiments.

#### Learning objectives
Next.js routing; server rendering/data fetch; responsive UI; loading/empty/error states.

#### Implementation scope
- Implement paginated event listing.
- Implement event detail page with event time, description and display availability.
- Show that displayed availability is indicative and rechecked during booking.
- Add loading, empty, not-found and API-error states.
- Keep business rules in backend.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Pages work on mobile and desktop.
- Pagination and detail links work.
- Loading/error/empty states are accessible.
- No client-side inventory decrement is treated as authoritative.

#### Verification plan
- Run frontend lint/typecheck/build.
- Manually browse list/detail with API online/offline.
- Check keyboard navigation and responsive viewport.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Event list/detail UI and reusable loading/error components

#### Learning review — explain without AI
- Why is displayed availability not a reservation?
- Which states should be server-rendered vs client-interactive?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### UI-002 — Build booking submission and asynchronous booking-status UX

- **Area:** UI
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** UI-001, QUEUE-001, BKG-001
- **Optional:** No

#### Business / technical context
Booking returns 202 and completes asynchronously, so the UI must not pretend a queued request is already confirmed.

#### Why this task exists
Correct status communication is part of the distributed workflow, not just presentation.

#### Learning objectives
Async command UX; polling/backoff; idempotent retry; status state rendering.

#### Implementation scope
- Add quantity selection and booking submit.
- Generate/reuse idempotency key for the same user action; do not create a new key on network retry.
- Handle 202 QUEUED and poll status with bounded backoff.
- Render QUEUED, RESERVING, PAYMENT_PENDING, PAYMENT_UNKNOWN, CONFIRMED, FAILED, EXPIRED.
- Show clear guidance for unknown payment and avoid encouraging duplicate payment submissions.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- A 202 response is displayed as processing, not success.
- Network retry keeps same idempotency key.
- Terminal states stop polling.
- 429 honors Retry-After.
- Unknown payment has safe explanatory messaging.

#### Verification plan
- Browser test with mocked or local API states.
- Run happy path and payment-unknown scenario.
- Throttle network and verify retry does not create duplicate bookings.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Booking form
- status page/panel and asynchronous status client

#### Learning review — explain without AI
- Why must 202 not be shown as confirmed?
- How does frontend preserve an idempotency key during retry?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### UI-003 — Build booking history and resilient user-facing states

- **Area:** UI
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** UI-002, BKG-001, TICKET-001, READ-001
- **Optional:** No

#### Business / technical context
Users need to inspect prior bookings and understand failures, expiration and delayed processing.

#### Why this task exists
A production-like experience explains backend state rather than hiding it.

#### Learning objectives
Query UI; pagination; accessible status; graceful degradation; error semantics.

#### Implementation scope
- Implement booking history list and booking detail.
- Show issued tickets for confirmed bookings, including ticket identifier and a safe QR display/payload retrieval flow. Do not expose raw QR secrets in URLs, logs or public event pages.
- Show booking, payment, reservation and ticket-issuance status separately where useful.
- Handle API unavailable, rate limited, stale event data and delayed projection states.
- Add retry action only where safe and preserve operation identity.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- History matches backend read model.
- Confirmed booking may briefly show ticket issuance as pending; the UI updates when `TicketIssued` projection arrives.
- Ticket QR/details are visible only to the owning attendee through the approved API boundary.
- Status is not inferred from payment alone.
- Error states provide actionable but safe next steps.
- Accessibility and responsive checks pass.

#### Verification plan
- Verify confirmed, failed, expired and unknown examples.
- Verify a confirmed booking displays tickets only after TicketIssued is projected; duplicate event delivery does not duplicate visible tickets.
- Stop backend and verify recoverable error state.
- Run frontend build/typecheck/lint.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Booking history/detail UI and state mapping

#### Learning review — explain without AI
- Why are booking status, payment status and ticket issuance status separate?
- Which UI actions are safe to retry?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.
