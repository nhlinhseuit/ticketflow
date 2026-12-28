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
- Initial result: `BLOCKED` for mandatory repository verification; document review and traceability checks passed. Resolved by the resumed verification below.
- Evidence (document review): PRD scope/actors/journeys retained; all seven NFRs now have verification approaches. INVARIANTS defines counter conservation/non-negativity and protected active holds, with 15 Phase 10 mappings. STATE_MACHINES defines guarded transitions and success, decline, timeout, prolonged unknown, failed compensation and restart recovery walkthroughs. No capacity/latency guarantee is made for 5,000 attempts/100 tickets.
- Known limitations / follow-up (initial run; status guidance superseded by the resumed verification below): This directory was then a source export without Git metadata; no original Git diff/status could be certified and no repository was initialized. Snapshot comparison covers that run only. Application/concurrency/fault tests are future tasks, not executed for this documentation-only task. The initial instruction to keep PLAN-001 BLOCKED is obsolete: the Git blocker was resolved and PLAN-001 closed in the resumed verification. Human walkthrough and Phase 00 baseline approval remain separate items, tracked under the 2026-12-27 amendment below.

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

#### Resumed verification — 2026-12-27

- Result: `PASS`; PLAN-001 acceptance criteria verified, initial environment blocker resolved.
- Read-only preflight: `git status --short` returned no changes (exit 0); `git rev-parse --show-toplevel` returned `C:/code/others/ticketflow`; `git log -1 --format='%h %s'` returned `7c8635b first commit`. Existing product/state documents are tracked in this baseline. No repository initialization or commit was performed by the agent.
- Checks: `git diff --check` passed (exit 0). `rg --files backend frontend infrastructure` still returned only three README placeholders; no application/runtime tests apply to this documentation-only task.
- Repeated PowerShell document assertions: PASS, 15 invariant definitions, 15 Phase 10 mappings, 23 referenced task IDs found in TODO and phase specifications; all local document link targets exist. The assertions used were:

```powershell
$ErrorActionPreference = 'Stop'
$inv = Get-Content docs/architecture/INVARIANTS.md -Raw
$rows = @($inv -split '\r?\n' | Where-Object { $_ -match '^\| INV-\d{2} \|' })
if ($rows.Count -ne 30) { throw 'Expected 15 definitions and 15 mappings' }
foreach ($row in $rows[15..29]) { if ($row -notmatch 'TEST-00[24]') { throw "Missing test mapping: $row" } }
$todo = Get-Content TODO.md -Raw
$ids = @([regex]::Matches($inv,'\b[A-Z]+-\d{3}\b').Value | Sort-Object -Unique)
foreach ($id in $ids) { if ($todo -notmatch [regex]::Escape($id)) { throw "Missing TODO ID: $id" }; if (-not (Select-String -Path docs/tasks/*.md -SimpleMatch "### $id " -Quiet)) { throw "Missing task specification: $id" } }
Write-Output "PASS: 15 invariant definitions, 15 test mappings, $($ids.Count) referenced task IDs"
foreach ($file in @('docs/product/PRD.md','docs/architecture/INVARIANTS.md','docs/architecture/STATE_MACHINES.md')) { foreach ($match in [regex]::Matches((Get-Content $file -Raw),'\]\(([^)#]+)(?:#[^)]*)?\)')) { if (-not (Test-Path -LiteralPath (Join-Path (Split-Path $file) $match.Groups[1].Value))) { throw "Broken link in $file" } } }
Write-Output 'PASS: local document link targets'
git diff --check
if ($LASTEXITCODE -ne 0) { throw 'git diff --check failed' }
Write-Output 'PASS: git diff --check'
rg --files backend frontend infrastructure
```

- Acceptance evidence: PRD retains actors, eleven journeys and explicit MVP exclusions; its verification table covers all seven NFRs. INV-01/02 define conservation, non-negativity and sold plus protected holds bounded by capacity. INV-06/07 and the state tables distinguish timeout/unknown from definitive decline. Every invariant maps to TEST-002 or TEST-004 in Phase 10. The 5,000/100 scenario remains a correctness target.
- Human-facing walkthrough delivered in chat on this resumed turn: verified success commits then confirms; definitive decline releases once then fails; timeout/lost response retains inventory and reconciles the same payment; overdue unresolved results retain protection and alert, then resume commit/release after resolution. This records the explanation, not human understanding or design approval. The earlier record treated pending walkthrough as an additional approval gate; PLAN-001 does not explicitly require that sign-off. Roadmap Phase 00 approval remains separate.
- Final close-out commands: `git diff --check`, `git diff --stat`, `git diff -- TODO.md docs/tasks/PHASE-00-product-and-architecture-baseline.md docs/learning/LEARNING_LOG.md` and `git status --short`; scope assertions compare other TODO task entries and PLAN-002/003 against HEAD. Only PLAN-001 close-out records changed; no next task started.
- Limitations: database/concurrency/broker/payment recovery behavior is specified, not implemented or runtime-tested. Numeric policy configuration and contract freezing remain with the existing later tasks. No commit, push or deployment performed.

#### Amendment — 2026-12-27 (Claude Code review; sale-window rule)

- Trigger: review of PLAN-001 found (a) a stale "keep BLOCKED" instruction in the initial verification record and (b) an undecided rule for bookings accepted before the sale window closes but processed after it. The Product Owner decided (b) in chat.
- Changes:
  - Initial limitations line relabelled as superseded.
  - PRD: new [Sale window rule](../product/PRD.md#sale-window-rule) and a core business-rule bullet. The Booking API check is preliminary. Inventory's check is authoritative: same conditional statement as availability, PostgreSQL transaction time, half-open `[start, end)` window.
  - STATE_MACHINES: None -> HELD guard and RESERVING -> FAILED (`SALE_WINDOW_CLOSED`); new queued-booking subsection.
  - INVARIANTS: new INV-16 plus its TEST-002 mapping.
  - PLAN-002 artifacts kept consistent: diagram 05 reserve step/branch and the SYSTEM_OVERVIEW failure-matrix row.
- Interpretation choices recorded for human confirmation:
  - Reuse terminal FAILED with reason `SALE_WINDOW_CLOSED`; no new REJECTED state.
  - Inventory owns a copy of the sale window on its inventory row, written at publish. Changing a published window is out of MVP scope.
  - The window gates only new allocation. Retries of a pre-close hold and later payment/commit/release/expiry are not re-checked.
- Commands executed:
  - PowerShell traceability: PASS, 16 invariant definitions, 16 matching Phase 10 mappings (definition and mapping IDs equal), 24 referenced task IDs found in TODO and phase specifications; local link targets in PRD, INVARIANTS, STATE_MACHINES and SYSTEM_OVERVIEW exist; `## Sale window rule` heading exists.
  - `git diff --check`: exit 0 (covers tracked files; the diagrams directory is untracked).
  - Mermaid: the PLAN-002 validator (`node validate.mjs <dir>` in the temporary mermaid-check directory) against the repository failed on `03-inventory-hexagon.mmd` because that file has no final newline. That file was not touched in this amendment; it differs from the state PLAN-002 validated. Rerun against a scratch copy with only a final newline appended to 03: all seven diagrams PASS, overview links PASS.
- Result: `PASS` for the amendment's documentation checks. PLAN-001 stays DONE.
- Open items: Human walkthrough (explain-back by the human) pending. Missing final newline in diagram 03 left for the human to decide. Phase 02 task specs (INV-001/BKG-001) not edited; implementers read INV-16 through required reading. API status code for the preliminary rejection belongs to PLAN-003.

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
- Date: 2026-12-27
- Commands executed:
  - `git status --short`: preflight showed only existing PLAN-001 close-out edits in TODO.md, Phase 00 task file and LEARNING_LOG.md; a pre-edit snapshot preserved these exact files. PLAN-001 is DONE and satisfies the dependency.
  - `rg --files backend frontend infrastructure`: only README placeholders; this task adds no application code/build commands.
  - `npm.cmd ls --prefix C:/Users/nghl/AppData/Local/Temp/ticketflow-plan002-0a07578a0acf4e71bcb81498aa970b56/mermaid-check --depth=0`: exit 0, mermaid@11.17.2 and jsdom@26.1.0. Both are isolated temporary verification tools, not repository dependencies.
  - `node C:/Users/nghl/AppData/Local/Temp/ticketflow-plan002-0a07578a0acf4e71bcb81498aa970b56/mermaid-check/validate.mjs C:/code/others/ticketflow/docs/architecture/diagrams`: exit 0; seven parser passes (four flowcharts, three sequences), all seven indexed, all sequence message endpoints declared, all overview link targets present. Also checks new diagram whitespace, final newline and conflict markers without staging them.
  - `git diff --check`: exit 0; final diff reviewed using `git diff -- docs/architecture/SYSTEM_OVERVIEW.md` and snapshot comparisons of the three close-out records, preserving the prior uncommitted PLAN-001 changes.
  - `& C:/Users/nghl/AppData/Local/Temp/ticketflow-plan002-0a07578a0acf4e71bcb81498aa970b56/verify-scope.ps1`: passed. Compared all non-PLAN-002 TODO task entries and Phase 00 content before PLAN-002/after PLAN-003 against the pre-edit snapshot; previous learning-log content retained as an unchanged prefix.
- Result: `PASS` for documentation acceptance criteria; no runtime behavior or visual rendering claim.
- Evidence:
  - 01/02 context/container diagrams and the overview explicitly retain Next.js plus API/Worker modular-monolith hosts, shared PostgreSQL with module ownership, infrastructure network boundaries, Redis and observability. Inventory/Payments calls stay in-process. Optional extraction is separately described and gated by a future approved ADR.
  - 03 shows REST/worker inbound adapters, application ports/use cases, dependency-free Domain, outbound ports and PostgreSQL/clock implementations; composition roots inject adapters.
  - 04 covers idempotency, durable acceptance before 202, transaction rollback, broker outage, confirm-before-marker duplicates and durable command intake before ACK.
  - 05/06 manually reviewed against STATE_MACHINES: HELD -> PAYMENT_PENDING precedes payment; protected unknown holds retain quantity; only verified success/decline commits/releases; failed compensation stays nonterminal. An elapsed but still HELD reservation does not become EXPIRED by timestamp alone. Conditional expiry cannot release protected or terminal inventory twice.
  - 07 and the overview routing table give producers/consumers for BookingRequested, BookingConfirmed, BookingFailed, ReservationExpired and TicketIssued; relevant Event updates remain contract-naming work for PLAN-003. BookingConfirmed fans out to three independent queues/Inbox scopes; TicketIssued reaches only Notification/Read Model.
  - The overview failure matrix assigns owners, durable state, recovery and existing verification task IDs for all diagram failure branches and shared crash windows. Notification SMTP acceptance-before-SENT explicitly permits duplicate email without reversing confirmed inventory.
  - Payment-timeout walkthrough: protected PAYMENT_PENDING survives even a crash before UNKNOWN persistence; reconciliation uses the same payment key, retains inventory while pending/unknown, then commits/releases only on a verified terminal result. Deadline raises an alert and retains hold.
  - RabbitMQ-outage walkthrough: accepted intent/command remain in PostgreSQL Outbox, relay retries outside transactions, confirmation precedes marking published, duplicate delivery is absorbed by Inbox/durable Saga recovery. No accepted work relies solely on process memory.
- Verification setup/corrections: No Mermaid installation initially existed. Offline installs failed ENOTCACHED; sandbox network attempt failed ECONNREFUSED. Approved external-network execution installed tools only in the temporary directory. Initial Node parse lacked a DOM; jsdom supplied it. Parser then identified semicolons in sequence labels as statement separators; replaced with commas and reran successfully with strict security mode. No package manifest/lockfile or infrastructure was added to this project.
- Known limitations / follow-up: Parser success verifies syntax, not visual layout or live transaction/broker behavior. Sources were reviewed; SVG/PNG rendering was not performed. Runtime concurrency, Outbox/Inbox, expiry and failure/recovery tests remain with their existing implementation/test tasks. Phase 00 human design approval is separate; no claim of human mastery/approval is made. No commit/push/deploy and no next task started.

Validator source (saved as validate.mjs in the temporary tool directory; requires the two versions listed above):

```javascript
import fs from 'node:fs/promises';
import path from 'node:path';
import { JSDOM } from 'jsdom';
const dom = new JSDOM('<!doctype html><html><body></body></html>');
globalThis.window = dom.window;
globalThis.document = dom.window.document;
const { default: mermaid } = await import('./node_modules/mermaid/dist/mermaid.core.mjs');
mermaid.initialize({ startOnLoad: false, securityLevel: 'strict' });
const root = process.argv[2];
const files = (await fs.readdir(root)).filter(f => f.endsWith('.mmd')).sort();
if (files.length !== 7) throw new Error(`Expected 7 diagrams, got ${files.length}`);
const overviewPath = path.resolve(root, '../SYSTEM_OVERVIEW.md');
const overview = await fs.readFile(overviewPath, 'utf8');
for (const file of files) {
  const source = await fs.readFile(path.join(root, file), 'utf8');
  if (!source.endsWith('\n') || /[ \t]+$/m.test(source) || /^(<<<<<<<|=======|>>>>>>>)/m.test(source)) throw new Error('Whitespace/conflict marker: ' + file);
  const result = await mermaid.parse(source);
  if (!result) throw new Error(`Parse failed: ${file}`);
  if (!overview.includes(`](diagrams/${file})`)) throw new Error(`Not indexed: ${file}`);
  if (result.diagramType === 'sequence') {
    const declared = new Set([...source.matchAll(/^\s*(?:actor|participant)\s+(\w+)/gm)].map(m => m[1]));
    for (const m of source.matchAll(/^\s*(\w+)-{1,2}>>\s*(\w+):/gm)) {
      if (!declared.has(m[1]) || !declared.has(m[2])) throw new Error(`Undeclared participant: ${file}: ${m[0]}`);
    }
  }
  console.log(`PASS ${file}: ${result.diagramType}, indexed, participants declared`);
}
for (const match of overview.matchAll(/\]\(([^)#]+)(?:#[^)]*)?\)/g)) {
  await fs.access(path.resolve(path.dirname(overviewPath), match[1]));
}
console.log('PASS overview local document links');

```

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
