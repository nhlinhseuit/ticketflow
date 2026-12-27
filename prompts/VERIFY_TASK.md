# Codex Prompt — Verify One Task

```text
Verify exactly one task: <TASK-ID>. Do not implement new features.

Read AGENTS.md, CONVENTIONS.md, TODO.md, the linked phase file, relevant tests and current code.
Inspect git status and preserve unrelated changes.

Create a verification matrix mapping each acceptance criterion to:
- automated test/check,
- exact command,
- actual result,
- evidence path or output,
- remaining gap.

Run available focused tests and relevant build/lint/type checks. For concurrency, database locking, message delivery or resilience behavior, use real dependencies via Testcontainers where the task requires them; mocks alone are not sufficient.

If a verification check is missing, report it. Do not silently implement a broad feature to make verification pass. A small test-only fix is allowed only within the task scope.

Update the task verification record and only its TODO status. Mark [x] only if all acceptance criteria have evidence; otherwise keep [~] or [!]. Append factual evidence to docs/learning/LEARNING_LOG.md. Stop after this task.
```
