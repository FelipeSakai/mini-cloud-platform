# Future Study Project: Mini Cloud Platform

## Purpose

This document captures a future study project idea inspired by AWS, but intentionally reduced to a realistic scope.

The goal is not to build a "mini AWS" in the broad sense. The goal is to build a focused multi-tenant platform product that teaches cloud-like backend and frontend concepts without becoming unfinishable.

## Project Idea

Build a small multi-tenant cloud platform centered on one main service:

- asynchronous job execution

Working name examples:

- Mini Cloud Platform
- Job Runner Cloud
- Task Platform

The product would let a user:

- authenticate into the platform
- belong to a tenant or workspace
- create projects inside a tenant
- submit jobs manually with a JSON payload
- track execution lifecycle
- inspect logs and failures
- retry failed jobs
- observe basic operational metrics

This keeps the product inspired by AWS concepts without trying to recreate many unrelated services at once.

## Why This Cut Makes Sense

Trying to build a full "mini AWS" would be too large because it quickly expands into several products at the same time:

- compute
- storage
- queues
- IAM
- billing
- observability
- networking
- databases
- deployment platform

That would create a project that is rich in ideas but very hard to finish.

The better cut is a platform with:

- one core service
- a few supporting platform capabilities
- a real operational frontend

The asynchronous jobs approach is strong because it still teaches:

- multi-tenancy
- auth and RBAC
- API design
- queue processing
- workers
- retries and idempotency
- execution history
- logs
- operational dashboards
- frontend state for async flows

## Product Vision

This future project should feel like a small B2B cloud product, not a generic CRUD app.

The platform would act as a control panel where teams can trigger and monitor background tasks for their projects.

Example mental model:

- "I have a workspace"
- "Inside it I have projects"
- "Each project can run jobs"
- "I can see what is queued, running, failed or completed"
- "I can inspect logs and retry failures"

## Recommended Scope For V1

### 1. IAM and Multi-Tenant Foundation

- user registration or owner bootstrap flow
- login
- access token and refresh token
- tenant or workspace model
- memberships
- simple roles such as `OWNER`, `ADMIN`, `MEMBER`

### 2. Projects

- create project
- list projects by tenant
- read project details
- basic project metadata

### 3. Jobs

- create a job manually
- choose a job type
- attach a JSON payload
- list jobs
- read job details
- cancel job when possible

### 4. Queue and Worker

- enqueue jobs
- worker consumes pending jobs
- transitions between execution states
- basic locking to avoid duplicate processing

### 5. Executions

- each job creates an execution record
- store `queued_at`, `started_at`, `finished_at`
- store execution result summary
- store error summary for failures

### 6. Retries

- configurable max attempts
- retry failed jobs
- optional simple backoff strategy

### 7. Logs

- persist text logs per execution
- expose logs by API
- show execution timeline in UI

### 8. Frontend

- login flow
- tenant selection
- project list
- jobs list
- job details page
- execution timeline
- logs viewer
- create job form

## Things Explicitly Out Of Scope For V1

To keep the project finishable, the following should stay out of the initial version:

- billing and subscriptions
- Kubernetes
- container orchestration
- real serverless runtime
- object storage service
- managed database service
- event bus with many primitives
- secrets manager
- autoscaling
- advanced observability stack
- production-grade distributed scheduling

These ideas can exist as future expansion notes, but should not block the main delivery.

## Suggested Technical Stack

The exact stack can change, but this is a good practical baseline:

- Backend: Node.js + TypeScript
- API: Fastify
- Database: PostgreSQL
- ORM: Drizzle ORM
- Queue: Redis + BullMQ
- Validation: Zod
- Auth: JWT + refresh tokens
- Frontend: Next.js or React + Vite
- UI: shadcn/ui or another lightweight component system
- Local infra: Docker Compose

## Domain Model Suggestion

Main entities:

- `users`
- `tenants`
- `memberships`
- `projects`
- `jobs`
- `job_executions`
- `job_logs`

Optional entities for later:

- `api_tokens`
- `job_types`
- `tenant_quotas`
- `webhooks`

## Core Status Model

Suggested job or execution statuses:

- `QUEUED`
- `RUNNING`
- `SUCCEEDED`
- `FAILED`
- `CANCELLED`

## Backend Modules Idea

One possible modular structure:

- `iam`
- `tenants`
- `projects`
- `jobs`
- `job-executions`
- `job-logs`
- `queue`

If desired, the queue integration can remain infrastructure-focused while the job lifecycle rules stay in service modules.

## Frontend Product Areas

The frontend should feel like a small operational cloud console.

Recommended sections:

- dashboard
- projects
- jobs
- executions
- logs
- members
- settings

Core UX goals:

- make async state obvious
- make failures understandable
- make retries and logs easy to inspect
- make tenant context explicit

## Incremental Roadmap

### Phase 0. Foundation

- app bootstrap
- env handling
- db connection
- migrations
- error handling
- logging

### Phase 1. IAM and Tenant Context

- auth
- memberships
- role checks
- tenant-aware requests

### Phase 2. Projects and Jobs API

- projects CRUD baseline
- create and read jobs
- status model

### Phase 3. Queue Processing

- Redis
- BullMQ
- worker
- execution lifecycle

### Phase 4. Logs and Retry Flows

- execution logs
- retry policy
- failure inspection

### Phase 5. Frontend Console

- auth screens
- dashboard
- jobs list
- job details
- logs visualization

### Phase 6. Small Platform Extras

- API tokens
- quotas
- filters
- simple metrics
- audit trail

## Future Expansion Ideas

Only after the core jobs platform is solid, future study directions could include:

- queue-only product features
- webhook delivery system
- scheduled jobs
- lightweight workflow orchestration
- file storage tied to jobs
- public API for external job submission

These should be treated as optional expansion, not required scope.

## Final Recommendation

Do not frame the project as "build a mini AWS" in implementation terms.

Frame it as:

> A multi-tenant cloud-inspired platform focused on asynchronous job execution, retries, logs and operational visibility.

That framing is:

- ambitious enough for serious study
- narrow enough to finish
- rich enough for portfolio value
- realistic enough to support both backend and frontend learning
