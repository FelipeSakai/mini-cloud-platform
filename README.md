# Mini Cloud Platform

Multi-tenant cloud-inspired platform focused on asynchronous job execution, retries, logs, and operational visibility.

## Goal

Build a realistic study project that feels like a small B2B cloud product instead of a generic CRUD app.

The platform should allow a team to:

- authenticate into the platform
- work inside a tenant/workspace
- create projects
- submit background jobs with JSON payloads
- track job lifecycle and execution attempts
- inspect logs and failures
- retry failed jobs

## Why This Project

This scope is narrow enough to finish and still strong enough to teach:

- multi-tenancy
- authentication and RBAC
- API design
- queue processing
- workers and retries
- execution history
- logs and operational UX

## Planned Stack

- Backend: NestJS
- Database: PostgreSQL
- Queue: Redis + BullMQ
- Validation: Zod or Nest DTO validation
- Frontend: Next.js
- Local infra: Docker Compose

## Repository Structure

```text
.
|- apps/
|  |- api/
|  \- web/
|- docs/
|- future-mini-cloud-project.md
|- docker-compose.yml
|- package.json
\- README.md
```

## Getting Started

1. Install API dependencies:

```bash
cd apps/api
npm install
```

2. Start local infrastructure from the repository root:

```bash
docker compose up -d
```

3. Run the API from the repository root:

```bash
npm run dev:api
```

## Initial Product Scope

V0 should cover only the core loop:

1. user login
2. single tenant context per user
3. create project
4. create manual job with JSON payload
5. enqueue and process job in a worker
6. store execution data
7. list jobs and inspect logs

Everything else should wait until this loop is working end to end.

## Main Domain Entities

- `users`
- `tenants`
- `memberships`
- `projects`
- `jobs`
- `job_executions`
- `job_logs`

## Execution Model

- A `job` represents the requested work.
- A `job_execution` represents one real attempt.
- A failed retry creates a new execution record instead of mutating history.
- Logs belong to a specific execution.

## Documentation

- `docs/roadmap.md`: delivery plan by phase
- `docs/architecture.md`: technical structure and module boundaries
- `docs/progress.md`: current project state and next step
- `docs/decision-log.md`: rationale and tradeoff history

## Study Mode

This repository is configured for study-oriented OpenCode sessions.

- `opencode.json` sets a study-focused default agent
- `AGENTS.md` defines the workflow rules for explanations and documentation
- `.opencode/agents/study-builder.md` is the primary agent for implementation
- `.opencode/agents/study-reviewer.md` is a reviewer agent for checking clarity and alignment

## Next Steps

1. Scaffold the NestJS API in `apps/api`
2. Add Docker services for PostgreSQL and Redis
3. Implement foundation modules and environment setup
4. Deliver the first vertical slice: auth -> project -> job -> execution -> logs
