# Phase 0 — Product & Architecture Baseline

**Phase:** Planned
**Rule:** This file is a plan, not evidence of completion. The root `TODO.md` is the only source of task status.

## Phase objective

Deliver the bounded outcomes listed by each task. Complete tasks in dependency order and verify each one before proceeding.

## Tasks

### PLAN-001 — Product requirements, business rules & invariants

- **Area:** Planning
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** None
- **Optional:** No

#### Business / technical context
The project needs a precise definition of what users can do and what the system must never violate.

#### Why this task exists
Architecture decisions are only meaningful when they trace back to business requirements and measurable constraints.

#### Learning objectives
Functional vs non-functional requirements; domain invariants; consistency boundaries; explicit non-goals.

#### Implementation scope
- Define actors and core user journeys: browse event, request booking, pay, see booking status/history.
- Define General Admission only; no seat map, refunds, coupons or real payment provider in MVP.
- Define booking, reservation and payment states in plain language.
- Record the 100-ticket / 5,000-attempt acceptance scenario as a correctness test, not a capacity promise.
- Define authoritative data: PostgreSQL for booking, inventory and payment state; Redis is never authoritative for inventory.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- PRD identifies in-scope and out-of-scope features.
- Inventory invariant is explicit: available + held + sold = total, with every quantity non-negative.
- At all times confirmed/sold tickets plus active held reservations do not exceed total capacity.
- Payment timeout is distinguished from definitive payment failure.
- Each non-functional requirement has a verification approach.

#### Verification plan
- Review PRD against every business feature in docs/product/PRD.md.
- Check that each invariant maps to at least one future test task in Phase 10.
- Human walkthrough: explain what happens when payment succeeds, fails, times out, or is unknown.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- docs/product/PRD.md
- docs/architecture/INVARIANTS.md
- docs/architecture/STATE_MACHINES.md

#### Learning review — explain without AI
- Why is available quantity not enough to describe inventory?
- Why is PAYMENT_UNKNOWN different from PAYMENT_FAILED?
- Which data can be eventually consistent, and which cannot?

#### Verification record (fill after implementation)
- Date: 2026-12-27
- Commands executed:
  - `git status --short`: exit 128, fatal: not a git repository. `Get-Location` confirmed C:/code/others/ticketflow; `Get-ChildItem -Force` confirmed no .git metadata.
  - `rg --files backend frontend infrastructure`: only three README placeholders; no application test/build commands exist yet, consistent with root README.
  - `git diff --check`: exit 129, not a Git repository; required check could not run.
  - Read-only PowerShell assertions on INVARIANTS.md: 15 definition rows plus 15 mapping rows; each mapping contains TEST-002 or TEST-004. Regex-extracted task IDs checked against TODO.md and `Select-String -Path docs/tasks/*.md -SimpleMatch "### $id " -Quiet`: PASS, 23 task IDs resolve. Local Markdown link target existence checks: PASS.
  - Snapshot diff review: `git -c core.autocrlf=false diff --no-index -- <snapshot-file> <current-file>` for the three product/state documents; exit 1 indicates differences, reviewed. Supplemental whitespace commands and final record-scope assertions are reproduced below.
- Verification-script correction: initial string Split assertion produced a false failure by splitting on characters; replaced with anchored regex splitting. Rerun passed; direct diff confirmed PLAN-002/003 unchanged.
- Result: `BLOCKED` for mandatory repository verification; document review and traceability checks passed.
- Evidence (document review): PRD scope/actors/journeys retained; all seven NFRs now have verification approaches. INVARIANTS defines counter conservation/non-negativity and protected active holds, with 15 Phase 10 mappings. STATE_MACHINES defines guarded transitions and success, decline, timeout, prolonged unknown, failed compensation and restart recovery walkthroughs. No capacity/latency guarantee is made for 5,000 attempts/100 tickets.
- Known limitations / follow-up: This directory is a source export without Git metadata; no original Git diff/status can be certified and no repository was initialized. Snapshot comparison covers this run only. Human walkthrough/Phase 00 baseline approval has not occurred and is not claimed. Application/concurrency/fault tests are future tasks, not executed for this documentation-only task. Keep PLAN-001 BLOCKED until required repository checks and human walkthrough are completed; do not start PLAN-002.

Supplemental final verification (PowerShell; snapshot created before any edits):

```powershell
$snapshot = 'C:\Users\nghl\AppData\Local\Temp\ticketflow-plan001-1c6e0c0da8b74ee2b5b8f741d3a250c1'
$files = @('docs/product/PRD.md','docs/architecture/INVARIANTS.md','docs/architecture/STATE_MACHINES.md','docs/tasks/PHASE-00-product-and-architecture-baseline.md','docs/learning/LEARNING_LOG.md','TODO.md')
foreach ($file in $files) {
    $diagnostics = @(git -c core.autocrlf=false diff --no-index --check -- (Join-Path $snapshot $file) $file 2>&1)
    if ($diagnostics.Count -gt 0 -or $LASTEXITCODE -gt 1) { throw "Whitespace check failed: $file $diagnostics" }
    Write-Output "PASS whitespace: $file (no diagnostics; diff exit $LASTEXITCODE)"
}
$before = Get-Content (Join-Path $snapshot 'TODO.md') -Raw
$after = Get-Content TODO.md -Raw
$pattern = '(?m)^- \[[^\]]\] \*\*\[(?!PLAN-001\])[^\r\n]+'
if (([regex]::Matches($before,$pattern).Value -join "`n") -cne ([regex]::Matches($after,$pattern).Value -join "`n")) { throw 'Other task status changed' }
$phasePath = 'docs/tasks/PHASE-00-product-and-architecture-baseline.md'
$beforePhase = (Get-Content (Join-Path $snapshot $phasePath) -Raw) -replace '\r\n',"`n"
$afterPhase = (Get-Content $phasePath -Raw) -replace '\r\n',"`n"
if (([regex]::Split($beforePhase,'(?m)^### PLAN-002')[1]) -cne ([regex]::Split($afterPhase,'(?m)^### PLAN-002')[1])) { throw 'Other Phase 00 task changed' }
Write-Output 'PASS: other TODO task statuses and PLAN-002/003 content unchanged'
```

Observed final result: six supplemental whitespace checks passed without diagnostics (exit 1 means snapshot differences); other task statuses and PLAN-002/003 content unchanged. This does not substitute for the blocked `git diff --check`.

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### PLAN-002 — System context, containers & critical sequence diagrams

- **Area:** Planning
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** PLAN-001
- **Optional:** No

#### Business / technical context
The system has multiple components and asynchronous workflows that are easy to misunderstand without explicit diagrams.

#### Why this task exists
A shared architecture map prevents Codex from inventing boundaries or changing the design while implementing a small task.

#### Learning objectives
C4 context/container views; sequence diagrams; sync vs async boundaries; trust boundaries; Hexagonal Architecture and Ports & Adapters; command vs Pub/Sub routing.

#### Implementation scope
- Draw system context and container diagrams for the initial modular-monolith deployment.
- Draw booking acceptance, inventory hold, payment, confirmation, compensation and expiry sequences.
- Show API, PostgreSQL, outbox relay, RabbitMQ, worker, Redis and observability roles.
- Mark which calls are in-process module calls initially and which cross a broker boundary.
- Include a Hexagonal Architecture/Ports & Adapters component view for Inventory: REST/Worker inbound adapters, inbound application use-case port, domain, outbound ports and PostgreSQL adapter.
- Include the Pub/Sub fan-out: one `BookingConfirmed` event copied to independent Ticket Issuance, Notification and Read Model queues.
- Document the later service-extraction target separately from the initial architecture.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Diagrams match the architecture described in docs/architecture/SYSTEM_OVERVIEW.md.
- The initial topology is clearly identified as a modular monolith with API and worker hosts, not prematurely deployed microservices.
- Every message/event has a producer and consumer.
- Every failure branch has an owner and recovery path.

#### Verification plan
- Review each sequence diagram against docs/architecture/STATE_MACHINES.md.
- Walk through the payment-timeout case and identify where the ticket remains held.
- Walk through RabbitMQ outage and confirm accepted work remains durable in PostgreSQL outbox.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- docs/architecture/diagrams/ (Mermaid source)
- docs/architecture/SYSTEM_OVERVIEW.md

#### Learning review — explain without AI
- Which parts need strong consistency?
- Why is an outbox needed if RabbitMQ is durable?
- Why is the first deployment not microservices?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### PLAN-003 — API contracts, event envelope & architecture decision records

- **Area:** Planning
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** PLAN-001, PLAN-002
- **Optional:** No

#### Business / technical context
Frontend, API, workers and future extracted services need stable contracts and traceable design decisions.

#### Why this task exists
Contracts make integration testable and ADRs record why a pattern was selected instead of treating technology choices as fashion.

#### Learning objectives
API contract design; event schema/versioning; command vs event routing; Pub/Sub; ADRs; correlation and causation identifiers; architecture trade-off analysis.

#### Implementation scope
- Specify booking request/response including 202 Accepted and booking status lookup.
- Specify event read endpoints and booking history endpoints.
- Define event envelope: messageId, eventType, schemaVersion, occurredAt, correlationId, causationId, aggregateId, payload.
- Define the command exchange/`booking.commands` work queue separately from the `ticketflow.domain-events` topic exchange and its three independent subscriber queues.
- Record decision criteria for synchronous call vs event, Pub/Sub vs competing consumers, Saga Choreography vs Orchestration, and why API Gateway/BFF/Event Sourcing are optional for the initial scope.
- Write ADRs for .NET modular monolith, PostgreSQL inventory authority, custom Outbox/Inbox, Saga orchestration, RabbitMQ and Redis usage.
- Do not freeze package versions until implementation tasks inspect current compatible stable releases.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- API contracts include success, validation, conflict, rate-limit and unavailable responses.
- Event envelope includes stable identity and version.
- ADR states context, decision, alternatives, trade-offs and consequences.
- No undocumented cross-module database access is allowed.

#### Verification plan
- Validate OpenAPI document when generated.
- Validate JSON event examples against schemas when added.
- Review each ADR for an explicit alternative and a reason it was rejected.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- docs/contracts/
- docs/adr/

#### Learning review — explain without AI
- Why use 202 for queued work?
- Why do events need messageId and schemaVersion?
- What would make us revisit the Outbox implementation?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.
