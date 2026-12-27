# Codex Prompt — Implement One TicketFlow Task

Copy this prompt into Codex and replace `<TASK-ID>` with exactly one ID from `TODO.md`.

```text
You are working in the TicketFlow repository. Implement exactly one task: <TASK-ID>.

Before editing, read:
- AGENTS.md
- CONVENTIONS.md
- TODO.md
- docs/implementation/ROADMAP.md
- the phase/task file linked from TODO.md for <TASK-ID>
- all relevant architecture, contract and ADR files
- the existing code and nearby tests in the affected area

Perform a read-only preflight first:
1. Check git status and preserve all existing user changes.
2. Confirm <TASK-ID> exists, is not DONE/DEFERRED, and its dependencies are complete.
3. Summarize the business problem, why the task exists, learning objective, exact scope, likely files, acceptance criteria and verification plan.
4. Identify unknowns or contradictions. If a missing decision changes business behavior, data consistency or architecture boundaries, stop and ask. Do not invent it.

Then implement only <TASK-ID>:
- Make the smallest complete change.
- Follow CONVENTIONS.md and existing patterns.
- Add or update tests that prove the task behavior.
- Include failure and recovery tests where the task involves reliability.
- Do not start the next task or perform unrelated refactors.
- Do not commit, push, deploy or change external resources.

Verification:
- Run focused tests first, then relevant broader build/lint/type checks.
- Run git diff --check and inspect the final diff.
- Report exact commands, exit codes and actual outcomes. Never claim a test passed if it was not run.

Mandatory close-out:
1. Update the Verification record inside the phase file with date, exact commands, result and evidence.
2. Update only <TASK-ID> in TODO.md: [x] only if all acceptance criteria pass with evidence; [~] if incomplete; [!] if blocked.
3. Append one row to the Change log table in TODO.md with actual date, Task ID, status change and verification summary.
4. Append a factual entry to docs/learning/LEARNING_LOG.md with code paths, invariant, tests, limitations and explain-back questions. Do not claim the human understands it.
5. Stop. Do not begin another task.

Final response must state: task ID/status, what changed, why it matters, key implementation flow, tests actually run, evidence, TODO/learning-log updates, remaining gaps and 2-4 questions I should be able to explain myself.
```
