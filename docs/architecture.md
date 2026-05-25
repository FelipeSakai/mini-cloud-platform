# Architecture

## Project Shape

The repository is prepared for a multi-app product:

- `apps/api`: NestJS backend
- `apps/web`: future frontend app

The API is the first implementation priority.

## Backend Modules

Initial module boundaries:

- `app`
- `config`
- `health`
- `auth`
- `tenants`
- `projects`
- `jobs`
- `job-executions`
- `job-logs`
- `queue`

## Core Domain Model

### users

- identity
- credentials
- timestamps

### tenants

- workspace identity
- owner metadata
- timestamps

### memberships

- user to tenant relationship
- role inside tenant

### projects

- belongs to tenant
- business grouping for jobs

### jobs

- belongs to project
- requested job type
- payload
- current status snapshot
- requested by user

### job_executions

- belongs to job
- attempt number
- execution status
- queued, started, and finished timestamps
- result summary or error summary

### job_logs

- belongs to execution
- ordered text events
- timestamp and level

## Status Model

Suggested statuses:

- `QUEUED`
- `RUNNING`
- `SUCCEEDED`
- `FAILED`
- `CANCELLED`

## Execution Flow

1. authenticated user submits a job
2. API stores the job request
3. API creates a queued execution attempt
4. queue receives a processing message
5. worker locks and processes the execution
6. worker writes logs during execution
7. worker finishes with success or failure
8. retry creates a new execution attempt

## Architectural Guidelines

- keep business rules in services, not controllers
- avoid custom repository layers until there is a real need
- keep BullMQ integration infrastructure-focused
- prefer explicit module boundaries over premature abstractions
- optimize for clarity over flexibility in V0

## Initial Infrastructure

- PostgreSQL for transactional data
- Redis for queue and worker coordination
- Docker Compose for local development

## First Vertical Slice

The first end-to-end delivery should prove:

- auth works
- project creation works
- job submission works
- queue processing works
- execution state can be observed
- logs are queryable
