# API

NestJS backend for the Mini Cloud Platform.

## Current Scope

This app currently provides only the initial project foundation:

- NestJS application bootstrap
- `/api/health` endpoint
- test setup

The next implementation targets are documented in `../../docs/roadmap.md`.

## Commands

From the repository root:

```bash
npm run dev:api
npm run build:api
npm run test:api
npm run test:e2e:api
```

From this directory:

```bash
npm run start:dev
npm run build
npm run test
npm run test:e2e
```

## Local Dependencies

Start infrastructure from the repository root:

```bash
docker compose up -d
```

Services expected by the project:

- PostgreSQL on `localhost:5432`
- Redis on `localhost:6379`

## Next Backend Milestones

1. environment and config module
2. database connection and migrations
3. auth and tenant context
4. projects module
5. jobs, executions, logs, and queue worker
