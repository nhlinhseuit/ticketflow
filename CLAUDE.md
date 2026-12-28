
@AGENTS.md

# Claude Code Instructions

## Working agreement

- Follow AGENTS.md as the primary repository instruction.
- Follow CONVENTIONS.md for engineering and architecture decisions.
- Treat TODO.md as the single source of truth for task status.
- Read the relevant task specification before implementation.
- Implement exactly one Task ID per execution.
- Never implement an entire phase in one prompt.
- Use plan mode before complex or cross-module changes.
- Explain the purpose and architectural significance of each task.
- Verify implementation with actual tests and commands.
- Never fabricate test results or mark tasks DONE without evidence.
- Update TODO.md, task verification records and LEARNING_LOG.md after each task.
- Preserve existing user changes.
- Do not automatically start the next task.

## Learning-first approach

The human is learning System Design and backend architecture.

For every task:
1. Explain which architecture concept is being implemented.
2. Explain why the system needs it.
3. Explain how the implementation works.
4. Explain important failure scenarios.
5. Explain how to verify the behavior.
6. Include questions the human should be able to answer after implementation.

Do not hide important architecture patterns behind frameworks or libraries.
