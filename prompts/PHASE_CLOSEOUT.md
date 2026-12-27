# Codex Prompt — Phase Close-out

```text
Perform a read-only phase close-out for Phase <NN>.

Read AGENTS.md, CONVENTIONS.md, TODO.md, ROADMAP.md and the phase task file. Inspect code, tests, CI evidence, git status and the learning log.

Report:
1. Each task's status and evidence.
2. Acceptance criteria not yet proven.
3. Architecture/contract drift.
4. Test and operational gaps.
5. Whether the phase exit gate is satisfied.
6. Recommended next phase/task, but do not start it.

Do not change task status or code during this review. If statuses conflict with evidence, identify the exact discrepancy and propose a correction for human approval.
```
