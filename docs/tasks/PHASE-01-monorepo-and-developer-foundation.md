# Phase 1 — Monorepo & Developer Foundation

**Phase:** Planned
**Rule:** This file is a plan, not evidence of completion. The root `TODO.md` is the only source of task status.

## Phase objective

Deliver the bounded outcomes listed by each task. Complete tasks in dependency order and verify each one before proceeding.

## Tasks

### REPO-001 — Initialize root monorepo structure and repository scripts

- **Area:** DevEx
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** PLAN-001
- **Optional:** No

#### Business / technical context
Frontend and backend must live in one repository without mixing their dependency trees or commands.

#### Why this task exists
A consistent root layout lets one developer and Codex navigate, test and review the whole product.

#### Learning objectives
Monorepo boundaries; root scripts; repeatable local development; repository hygiene.

#### Implementation scope
- Create frontend/, backend/, infrastructure/, docs/, prompts/, scripts/ and tests/ directories as specified in CONVENTIONS.md.
- Add .gitignore and .editorconfig appropriate for Node, .NET, Docker and generated artifacts.
- Add root README with setup map and links to TODO, conventions and architecture.
- Add scripts only when their implementation and shell compatibility are verified; do not create fake commands.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Frontend and backend have separate manifests/solutions.
- Root docs are discoverable and no generated build output is tracked.
- git diff --check passes.
- README clearly says which applications are not yet implemented.

#### Verification plan
- Run git status --short and git diff --check.
- Inspect tracked files for node_modules, bin, obj, .next, secrets or local database volumes.
- Run any root scripts that were actually created.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Root repository skeleton
- .gitignore
- .editorconfig
- README.md

#### Learning review — explain without AI
- Why use one repo but separate frontend/backend toolchains?
- Which files are source of truth for architecture and progress?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### BE-001 — Create .NET 10 solution, API host, Worker host and module boundaries

- **Area:** Backend
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** REPO-001, PLAN-003
- **Optional:** No

#### Business / technical context
The backend needs HTTP endpoints and durable background processing while preserving modular-monolith boundaries.

#### Why this task exists
Separate hosts allow API and workers to scale/restart independently without pretending they are microservices; modules remain in-process and share a controlled database boundary initially.

#### Learning objectives
ASP.NET Core composition root; .NET Worker Service; dependency injection; Modular Monolith; Hexagonal Architecture; Ports & Adapters; dependency inversion; options validation.

#### Implementation scope
- Create TicketFlow.sln targeting net10.0.
- Create API and Worker executable hosts.
- Create module boundaries for Events, Bookings, Inventory, Payments, Tickets, Notifications and ReadModel, plus shared BuildingBlocks only where justified.
- Demonstrate an enforceable Hexagonal Architecture boundary in Inventory with `Inventory.Domain`, `Inventory.Application` and `Inventory.Infrastructure` projects: Domain has no infrastructure/framework dependency; Application depends on Domain and defines inbound use cases/outbound ports; Infrastructure implements outbound ports; API/Worker hosts compose adapters.
- Keep HTTP endpoints and RabbitMQ consumers as inbound adapters that call application use cases; keep PostgreSQL/Npgsql, clock and external-provider integrations as outbound adapters. Do not put business rules in controllers or consumers.
- Other modules may begin with module-local Domain/Application/Infrastructure folders and evolve to separate projects only when needed; do not create empty project proliferation.
- Add health endpoints and configuration binding with startup validation.
- Do not add MediatR, MassTransit or Wolverine by default; core Outbox/Inbox/Saga learning paths will be explicit unless an ADR changes that decision.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- dotnet build succeeds.
- API starts and health endpoint returns healthy/degraded accurately.
- Worker starts and shuts down gracefully on cancellation.
- Project references do not create circular dependencies.
- Inventory dependency direction is enforced: Domain -> no project references; Application -> Domain; Infrastructure -> Application/Domain; hosts -> Application/Infrastructure. Domain/Application do not reference ASP.NET Core, EF Core or Npgsql.
- Inventory exposes at least one inbound use-case port (e.g. `IReserveInventoryUseCase`) and at least one outbound port (e.g. `IInventoryRepository`); Infrastructure provides a PostgreSQL adapter and tests can provide a fake adapter.
- Each module has an explicit public application contract; other modules do not read its tables directly.

#### Verification plan
- dotnet build backend/TicketFlow.sln.
- dotnet test backend/TicketFlow.sln.
- Run API and Worker locally; check health endpoint and Ctrl+C shutdown.
- Run an architecture/dependency test or inspect project references to verify the Inventory dependency direction.
- Compile a unit test using a fake `IInventoryRepository` without PostgreSQL to prove the application boundary is replaceable.
- Record exact commands and observed output in this task card.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- backend/TicketFlow.sln
- API host
- Worker host
- module project skeleton

#### Learning review — explain without AI
- Why are API and Worker separate hosts but still a modular monolith?
- What is an inbound port versus an outbound port?
- Why must Domain/Application not depend on EF Core or ASP.NET Core?
- Why can both REST and RabbitMQ adapters call the same use case?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### FE-001 — Create Next.js frontend shell and typed API client boundary

- **Area:** UI
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** REPO-001, PLAN-003
- **Optional:** No

#### Business / technical context
The user needs a small web interface to exercise the booking system; frontend must not own business invariants.

#### Why this task exists
A clean UI boundary makes the project demonstrable while keeping booking correctness in .NET/PostgreSQL.

#### Learning objectives
Next.js App Router; server/client component boundaries; typed API client; loading/error states.

#### Implementation scope
- Initialize Next.js + TypeScript in frontend/ticketflow-web.
- Create shared layout, navigation and design tokens.
- Create a typed fetch client with base URL and centralized error mapping.
- Add environment example without secrets.
- Create placeholder routes for events, event detail, booking status and booking history.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- Next.js dev server runs.
- TypeScript check and lint pass.
- API base URL is configuration-driven.
- No booking/inventory business rule is implemented in frontend.

#### Verification plan
- npm install using the package manager lockfile.
- npm run dev and open the placeholder routes.
- npm run lint and npm run typecheck (or documented equivalents).

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- Next.js app shell and typed API client

#### Learning review — explain without AI
- Why must frontend availability be treated as display-only?
- Where should API error-to-UI mapping live?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### INFRA-001 — Add local PostgreSQL, RabbitMQ and Redis with Docker Compose

- **Area:** Infrastructure
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** REPO-001, PLAN-003
- **Optional:** No

#### Business / technical context
The application needs repeatable infrastructure for persistence, messaging and caching.

#### Why this task exists
Local reproducibility is necessary for integration tests and failure experiments.

#### Learning objectives
Containerized development dependencies; durable volumes; health checks; service readiness.

#### Implementation scope
- Add PostgreSQL with named volume and health check.
- Add RabbitMQ with management UI and health check.
- Add Redis with health check.
- Use environment variables and safe local defaults; never commit production credentials.
- Document ports, local URLs and reset-data warning.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- docker compose config validates.
- docker compose up -d starts all dependencies.
- All three health checks pass.
- A documented command can stop services without deleting volumes; destructive reset is explicit.

#### Verification plan
- docker compose config.
- docker compose up -d.
- docker compose ps and inspect health.
- Connect from API host or a documented client to each dependency.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- infrastructure/docker-compose.yml and local setup instructions

#### Learning review — explain without AI
- Why is a broker not a replacement for a database?
- Why should local credentials differ from production secrets?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.

---

### DEV-001 — Add formatting, build/test scripts and CI quality gates

- **Area:** DevEx
- **Status:** See root `TODO.md` (single source of truth)
- **Depends on:** BE-001, FE-001
- **Optional:** No

#### Business / technical context
Contributors and Codex need deterministic commands to verify changes.

#### Why this task exists
A task cannot be objectively completed if nobody knows which checks must pass.

#### Learning objectives
Build pipelines; lint/type checks; reproducible verification; CI feedback.

#### Implementation scope
- Add backend format/build/test commands.
- Add frontend lint/typecheck/build commands.
- Add CI workflow for pull requests.
- Add git diff whitespace check.
- Do not make integration tests depend on developer-local services unless Testcontainers manages them.

#### Out of scope
- Do not implement unrelated tasks or start the next task automatically.
- Do not introduce a new infrastructure dependency unless this task requires it and an ADR records the reason.
- Do not silently change a previously approved invariant or contract.

#### Acceptance criteria
- CI runs on a clean checkout.
- Failure of any required command fails the workflow.
- README lists canonical commands.
- No secrets are required for ordinary CI.

#### Verification plan
- Run all documented local checks.
- Create or inspect CI run on a branch if remote access is configured.
- Verify a deliberately failing check causes CI failure, if practical.

**Commands:** Use the canonical commands in `CONVENTIONS.md` and `README.md`. If the scaffold does not yet contain an executable command, discover the actual command after setup and record it below. Never invent a passing result.

#### Expected output / artifacts
- scripts/
- CI workflow
- documented canonical verification commands

#### Learning review — explain without AI
- Which checks are fast local checks vs integration checks?
- Why should CI fail rather than merely report warnings?

#### Verification record (fill after implementation)
- Date:
- Commands executed:
- Result: `NOT_RUN`
- Evidence (test name, output, dashboard, trace or report):
- Known limitations / follow-up:

#### Completion rule
This task may be marked `DONE` in the root `TODO.md` only when every acceptance criterion has observable evidence and all required verification has actually run. If environment limitations prevent verification, leave it `IN_PROGRESS` or `BLOCKED` and state the exact blocker.
