# Codex Repository Instructions — TicketFlow

You are working in TicketFlow, an educational high-concurrency ticket-booking system. Your job is to implement one explicitly requested task at a time. The human is the Product Owner / Technical Lead and owns architecture decisions.

## Required reading before every task
1. `AGENTS.md`
2. `CONVENTIONS.md`
3. `TODO.md` (the single source of task status)
4. `docs/implementation/ROADMAP.md`
5. The phase file linked from the requested Task ID in `TODO.md`
6. Relevant product, architecture, contract and ADR documents, including `docs/architecture/PATTERN_COVERAGE.md` and `docs/architecture/MESSAGE_TOPOLOGY.md` when messaging/architecture is affected
7. Existing code and nearby tests in the affected area

## Task execution rules
- Work only on the Task ID explicitly named by the user. Never select or start the next task automatically.
- First perform a read-only preflight: inspect `git status`, relevant files, existing patterns, dependencies and available verification commands.
- Before editing, summarize the task purpose, dependencies, exact scope, files likely to change, acceptance criteria and verification plan. The user's explicit task prompt authorizes that one task; do not ask for approval again unless a material product/architecture decision is missing.
- Implement the smallest complete change. Preserve unrelated user changes. Do not reset, overwrite or clean files you did not create.
- Do not silently expand scope, change approved contracts, add infrastructure, or introduce a framework that hides a core learning objective. Record a proposed architecture change in an ADR and stop for human decision when it changes system behavior or boundaries.
- Keep business rules and invariants in the backend. The frontend must never be authoritative for inventory or payment state.
- Use .NET 10 LTS for backend unless a human-approved ADR changes it. Use the current stable Next.js release compatible with the repository's Node version; preserve the lockfile.
- Do not claim exactly-once message delivery. Design for at-least-once delivery plus idempotent processing.
- Preserve the distinction between `booking.commands` work distribution and domain-event Pub/Sub. Each independent subscriber (Read Model, Notification, Ticket Issuance) gets its own durable queue and inbox scope.
- Ticket issuance may only run after `BookingConfirmed`; create exactly one ticket record per booking quantity using transaction + uniqueness + inbox idempotency.
- Notification intake must persist delivery intent before ACK. Do not claim SMTP/email delivery is exactly once; record and explain the external-side-effect crash window.
- Never hold a database transaction open while waiting for network, RabbitMQ, payment or notification calls.
- Never treat payment timeout as definitive failure. Keep unknown outcomes recoverable and reconcile them.
- Never use Redis as the source of truth for ticket inventory.
- Do not mark a task Done because code was written. Done requires acceptance criteria and verification evidence.

## Mandatory close-out after every task
1. Run focused tests and relevant broader checks. Inspect the final diff.
2. Update the task's **Verification record** in its phase file with actual date, exact commands, result and evidence. Do not fabricate output.
3. Update exactly that task's status in root `TODO.md`:
   - `[ ]` = NOT_STARTED
   - `[~]` = IN_PROGRESS
   - `[!]` = BLOCKED
   - `[x]` = DONE (only after all acceptance criteria and verification pass)
   - `[-]` = DEFERRED / OPTIONAL (requires human decision)
4. Append one row to the `Change log` table in `TODO.md` with actual date, Task ID, status change and verification summary.
5. Append a concise factual entry to `docs/learning/LEARNING_LOG.md`: what changed, important code paths, invariants, tests run and open questions. Do not write that the human understands it; list explain-back questions for the human.
6. If partially implemented or verification fails, keep `[~]`; if an external/environment blocker prevents progress, use `[!]` and explain it. Do not mark Done.
7. Do not change status of other tasks or start another task.
8. Report files changed, behavior added, exact checks run, pass/fail, TODO status and anything not verified.

## Verification and quality
- Prefer tests against real PostgreSQL/RabbitMQ/Redis using Testcontainers for behavior that depends on database locks, transactions or broker acknowledgements.
- Unit tests are not sufficient evidence for concurrency, outbox crash windows, inbox deduplication or RabbitMQ delivery semantics.
- For every failure-handling feature, test both the failure and the recovery path.
- For performance claims, record machine/runtime/database settings and actual measurements. Do not present a 5,000-VU test target as a guaranteed capacity claim.
- Run `git diff --check` before close-out.
- Do not commit, push, deploy, change cloud resources or use production credentials unless the user explicitly asks.

## Repository ownership
- `CONVENTIONS.md`: durable engineering conventions.
- `TODO.md`: only authoritative task-status index.
- `docs/tasks/`: task purpose, scope, acceptance criteria, verification and learning review.
- `docs/implementation/ROADMAP.md`: phase/dependency order, not task status.
- `docs/architecture/` and `docs/adr/`: approved system design and decisions.
- `docs/learning/LEARNING_LOG.md`: factual implementation notes and human explain-back prompts.
- `prompts/`: reusable prompts; do not duplicate all instructions in every prompt.
