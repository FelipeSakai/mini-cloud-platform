# Roadmap

## Principles

- keep V0 small
- prefer vertical slices over wide unfinished modules
- avoid heavy abstractions early
- ship backend flow before polishing frontend

## V0: Core Loop

Goal: prove the platform works end to end.

Deliverables:

- NestJS API running locally
- PostgreSQL and Redis running through Docker Compose
- authentication with a single tenant context
- project creation
- manual job submission with JSON payload
- worker processing through BullMQ
- execution records with status transitions
- execution logs visible by API

Exit criteria:

- a user can create a project
- a user can submit a job
- the worker processes the job
- the API shows status, attempts, and logs

## V1: Tenant-Aware Product

Goal: make the system feel like a real product.

Deliverables:

- memberships and roles: `OWNER`, `ADMIN`, `MEMBER`
- tenant-aware authorization
- jobs list with filters by status and project
- job details with execution timeline
- retry failed jobs
- basic dashboard metrics

Exit criteria:

- multiple users can belong to the same tenant
- permissions are enforced correctly
- failed jobs can be retried safely

## V1.1: Operational Polish

Goal: improve maintainability and operator UX.

Deliverables:

- audit trail for important actions
- cancel job when supported
- simple backoff policy
- API tokens for non-user submissions
- better error and validation responses

## Out Of Scope For Early Delivery

- billing
- kubernetes
- container orchestration
- file storage service
- event bus with multiple primitives
- advanced metrics stack
- autoscaling
- workflow engine

## Suggested Implementation Order

### Phase 0. Repository Foundation

- repo structure
- environment strategy
- Docker Compose
- NestJS scaffold
- health check

### Phase 1. Platform Foundation

- database connection
- migrations
- request validation
- app config
- structured logging

### Phase 2. IAM

- owner bootstrap or seed user
- login
- access token
- tenant context resolution

### Phase 3. Projects

- create project
- list projects
- read project details

### Phase 4. Jobs and Queue

- create job
- enqueue job
- worker consumption
- status lifecycle

### Phase 5. Executions and Logs

- execution attempt records
- timestamps and result summary
- execution log persistence
- job detail queries

### Phase 6. Retry Flow

- max attempts
- retry endpoint
- idempotency rules

### Phase 7. Frontend Console

- login
- project list
- jobs list
- job details
- logs viewer

## Time Estimate

Part-time, solo development:

- V0: 4 to 8 weeks
- V1: 2 to 4 additional months depending on frontend polish

## Success Criteria

This project is successful if it demonstrates:

- solid backend architecture
- clear tenant boundaries
- correct async processing lifecycle
- usable operational frontend
- realistic tradeoff decisions
