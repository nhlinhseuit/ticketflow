# Codex Prompt — Repository Orientation (Read Only)

```text
Read AGENTS.md, CONVENTIONS.md, TODO.md, docs/implementation/ROADMAP.md, docs/product/PRD.md and docs/architecture/.
Inspect the current repository and git status. Do not edit files.

Report:
1. Current repo state and what is implemented vs planned.
2. The product's core workflow and non-negotiable invariants.
3. Current phase and the first task whose dependencies are complete.
4. Relevant commands that actually exist.
5. Risks, ambiguities or conflicts among docs/code.
6. Recommended next single Task ID and why.

Do not mark TODO items complete and do not begin implementation.
```

Before discussing message consumers or queue changes, also read `docs/architecture/MESSAGE_TOPOLOGY.md` and `docs/architecture/PATTERN_COVERAGE.md`. Preserve separate command work distribution and Pub/Sub fan-out queues.
