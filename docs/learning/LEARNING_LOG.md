# Learning Log

This file records verified implementation facts. Codex may append factual notes after a task, but it must not claim the human has mastered the topic.

## Entry template

### [DATE] [TASK-ID] — [TASK TITLE]
- **Problem addressed:**
- **Implementation summary:**
- **Important code paths:**
- **Invariant / behavior protected:**
- **Verification run:** exact commands and observed result
- **Evidence:** test names, output, traces, dashboard panels or report path
- **Trade-off / limitation:**
- **Explain-back questions for the human:**
- **Human notes (fill yourself):**

---

_No implementation tasks have been completed in this starter scaffold._

### 2026-12-27 PLAN-001 — Product requirements, business rules & invariants
- **Problem addressed:** Active-held accounting and ambiguous payment recovery were underspecified in the planning scaffold.
- **Implementation summary:** Refined PRD assumptions/scope and seven NFR verification approaches; defined 15 numbered invariants with existing Phase 10 task mappings; documented guarded state transitions and crash/recovery paths. Kept 5,000 attempts/100 tickets as a correctness target.
- **Important code paths:** None added. Future reserve/protect/commit/release paths belong to Inventory; payment observation and recovery belong to the persisted Saga. Relevant documents: docs/product/PRD.md, docs/architecture/INVARIANTS.md and docs/architecture/STATE_MACHINES.md.
- **Invariant / behavior protected:** Pending/unknown holds count as held even after expiry; payment protection precedes invocation; verified success commits, definitive decline releases, unresolved outcomes remain protected and alert. Subscriber failure cannot undo confirmation; SMTP may duplicate after acceptance-before-SENT crash.
- **Verification run:** `git status --short` failed (128); `git diff --check` failed (129), no .git metadata. PowerShell traceability/link assertions passed: 15 definitions, 15 Phase 10 mappings, 23 referenced task IDs found in TODO and phase files. Snapshot `git -c core.autocrlf=false diff --no-index --check -- <snapshot-file> <current-file>` checks cover six changed documents with no whitespace diagnostics; exact loop and scope assertions are recorded in PLAN-001's verification record.
- **Evidence:** PLAN-001 verification record includes acceptance review, commands, results and blocker. No application, concurrency or fault tests were run; only README placeholders exist in application directories.
- **Trade-off / limitation:** Unknown payments may reduce availability until reconciliation/manual resolution. Source export has no Git baseline; supplemental snapshot review cannot certify Git status. Human walkthrough and phase approval remain pending. PLAN-001 is BLOCKED; no other task started.
- **Explain-back questions for the human:** Why does an elapsed protected hold still count as held? What happens when payment succeeds but its response is lost? Why must failed compensation remain nonterminal? Why can cumulative successful holds exceed 100 without overselling? Which crash window may duplicate email?
- **Human notes (fill yourself):**

### 2026-12-27 PLAN-001 — Resumed verification and close-out

- **What changed:** Rechecked the existing product/state baseline and updated only PLAN-001 close-out records after Git became available at 7c8635b. No application code or new product behavior added.
- **Important paths/invariants:** PRD, INVARIANTS and STATE_MACHINES remain unchanged this turn. Protected payment holds count toward held inventory; success commits, definitive decline releases, unknown outcomes reconcile without premature release.
- **Verification:** `git status --short` initially clean; `git rev-parse --show-toplevel` confirmed this repository; `git log -1 --format='%h %s'` identified the baseline. `git diff --check` passed. Repeated PowerShell assertions passed for 15 invariant definitions, 15 Phase 10 mappings, 23 task references and local link targets. Exact commands are in the resumed PLAN-001 verification record; final diff and task-scope checks cover the three close-out files.
- **Walkthrough:** Explained success, decline, timeout/lost response and overdue unknown recovery in chat. This is evidence of explanation, not a claim of human mastery or Phase 00 approval.
- **Result/limitations:** PLAN-001 DONE; initial missing-Git blocker resolved. No runtime/concurrency tests exist yet; future tasks retain responsibility for behavioral evidence. PLAN-002 not started.
- **Explain-back questions:** Why must a timed-out payment keep its hold? When can a failed booking become terminal? Why is phase design approval distinct from completing this document task?

### 2026-12-27 PLAN-002 — Architecture views and critical sequences

- **What changed:** Added seven editable Mermaid sources under docs/architecture/diagrams and expanded SYSTEM_OVERVIEW with diagram navigation, in-process/network boundaries, producer/consumer routing, failure ownership/recovery and payment-timeout/broker-outage walkthroughs. Clarified Booking Saga ownership and publish-before-confirm/mark ordering without changing architecture boundaries.
- **Important paths:** No application code added. Documents trace API acceptance -> Outbox -> command intake/persisted Saga -> Inventory/Payment application ports -> finalization -> independent subscribers. Inventory remains the ports/adapters reference module.
- **Invariants protected:** Short module-owned transactions; protect before payment; unknown is not decline; elapsed HELD is not yet EXPIRED; idempotent commit/release/expiry; separate subscriber Inbox scopes; one ticket per quantity ordinal; SMTP crash window permits duplicate email.
- **Verification:** Mermaid 11.17.2 with jsdom 26.1.0 in a temporary directory parsed all seven sources; validator checked overview indexing/local links, declared sequence endpoints and new-file whitespace/conflict markers. Exact node command/source, parser corrections and evidence are in PLAN-002's verification record. `git diff --check` passed; final scope comparisons preserved PLAN-001 close-out work and other task states/sections.
- **Limitations:** No visual SVG/PNG render or live database/broker tests; future implementation tasks own runtime evidence. No project dependency, contract freeze, infrastructure or service extraction introduced. PLAN-002 DONE; PLAN-003 not started. Phase 00 approval remains with the human.
- **Explain-back questions:** Why does an ACK after durable Saga intake not imply booking confirmation? Where does quantity stay after a lost payment response? Why does a publisher confirm still require consumer deduplication? How do three independent queues isolate a failed notification subscriber? Which dependency arrows keep Inventory.Domain independent?

### 2026-12-27 PLAN-001 — Amendment: sale-window rule (Claude Code review)

- **What changed:** Relabelled the stale initial "keep BLOCKED" limitation as superseded. Added the Product Owner's sale-window rule to PRD (new "Sale window rule" section), STATE_MACHINES (None -> HELD guard, RESERVING -> FAILED with `SALE_WINDOW_CLOSED`) and INVARIANTS (INV-16 with TEST-002 mapping). Diagram 05 and the SYSTEM_OVERVIEW failure row were updated to stay consistent.
- **Important paths/invariants:** Two checks serve two purposes. The Booking API check is a non-authoritative fail-fast. The Inventory reservation is authoritative: the window condition sits in the same conditional `UPDATE` as `available >= q` and uses PostgreSQL transaction time, so no gap exists between check and allocation. The window is half-open, `[start, end)`. Inventory stores its own copy of the window; Events tables are never read by Inventory. The window gates new allocation only; pre-close holds proceed after close.
- **Verification:** 16/16 invariant definitions and mappings, 24 task references, local links and `git diff --check` passed. Mermaid parse passed for all seven diagrams on a scratch copy; the repository copy of diagram 03 has no final newline (not changed here).
- **Limitations/open questions:** FAILED reused instead of a new REJECTED state; published sale-window changes are out of MVP scope; API status code for preliminary rejection is PLAN-003. Human walkthrough still pending.
- **Explain-back questions:** Why is a 202 at 10:59:50 not a promise of a ticket? Why must the window check be in the same statement as the availability check rather than a separate SELECT first? Why use PostgreSQL time instead of the worker's clock? Why may a hold taken at 10:59:58 still be paid and confirmed at 11:03?
- **Human notes (fill yourself):**
