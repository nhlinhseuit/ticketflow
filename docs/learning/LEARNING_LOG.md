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
