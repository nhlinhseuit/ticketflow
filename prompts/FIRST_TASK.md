# First Codex Run — PLAN-001

Paste this into Codex after opening the repository.

```text
Implement exactly PLAN-001: Product requirements, business rules & invariants.

Read AGENTS.md, CONVENTIONS.md, TODO.md, docs/implementation/ROADMAP.md and the Phase 00 task specification. Inspect the current repository and git status first.

This is a documentation-only task. Do not create application code, package manifests, infrastructure or later-phase plans beyond the files explicitly listed in PLAN-001.

First summarize the current assumptions and identify any contradictory requirements. Then refine docs/product/PRD.md, docs/architecture/INVARIANTS.md and docs/architecture/STATE_MACHINES.md so that the business scope, inventory invariants, booking/reservation/payment states and unknown-payment policy are explicit. Keep the 5,000-attempt/100-ticket scenario as a correctness test target, not a capacity promise.

Verify that every invariant maps to a future test task in TODO.md and docs/tasks/. Run git diff --check. Do not mark PLAN-001 Done unless the documents are internally consistent and the verification is recorded.

Finally update only PLAN-001 in TODO.md, add a Change log row, fill its verification record in the Phase 00 task file, append a factual learning-log entry, and stop. Mark it Done only if all acceptance criteria have evidence. Do not start PLAN-002.
```
