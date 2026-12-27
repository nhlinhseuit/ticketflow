# Codex Prompt — Review One Task Diff

```text
Review the implementation of <TASK-ID> as a skeptical senior engineer. Do not modify files unless I explicitly ask for remediation.

Read repository instructions, conventions, task specification and relevant ADRs. Inspect the complete diff and tests.

Review for:
- Business invariant violations.
- Race conditions and transaction boundaries.
- Idempotency and duplicate side effects.
- Failure/recovery gaps.
- Missing timeout/retry limits.
- Message ACK/outbox/inbox correctness.
- Security, secret/PII logging and input validation.
- Observability gaps.
- Unnecessary complexity or scope creep.
- Tests that only test mocks instead of real semantics.

For each finding, include severity, file/line, scenario, impact and recommended fix. Map findings to task acceptance criteria. Do not mark TODO Done. End with a review verdict and exact missing evidence.
```
