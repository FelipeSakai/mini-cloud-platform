# Decision Log

## 2026-05-25 - Narrow the Product Scope to Async Jobs Platform

Decision:

Build a cloud-inspired multi-tenant platform focused on asynchronous job execution instead of trying to build a broad mini AWS.

Why:

- the narrower scope is still rich in backend concepts
- it is much more likely to be finished
- it produces a stronger product story than unrelated service experiments

Alternatives considered:

- broader mini AWS style platform
- generic admin CRUD product

Consequence:

The roadmap can stay centered on one strong domain flow: submit job, process job, observe execution, inspect logs, retry failure.

## 2026-05-25 - Choose NestJS for the Backend

Decision:

Use NestJS as the backend framework.

Why:

- the project naturally breaks into modules such as auth, tenants, projects, jobs, executions, and logs
- NestJS is strong for study of modular architecture, dependency injection, guards, and structured backend design
- it fits the goal of learning how a product backend is organized

Alternatives considered:

- Express for maximum market familiarity
- Fastify alone for a more minimal and lower-level HTTP setup

Consequence:

The project will favor clear module boundaries and service organization over the most minimal HTTP setup.

## 2026-05-25 - Keep the Initial Implementation as a Small Vertical Slice

Decision:

Start with a smaller V0 instead of implementing the entire initial scope at once.

Why:

- it reduces the chance of unfinished infrastructure work
- it lets the first meaningful flow become visible earlier
- it is better for study because each phase has a clear outcome

Alternatives considered:

- implementing all planned platform modules before end-to-end validation

Consequence:

The next work should focus on the smallest path that proves the system: configuration, database, auth base, projects, jobs, executions, and logs.

## 2026-05-25 - Make Documentation a Required Part of Each Meaningful Change

Decision:

Treat progress tracking and rationale logging as part of the implementation workflow.

Why:

- this repository is meant for study, not only delivery
- architectural understanding improves when decisions are recorded close to the changes
- future sessions become easier because the current state stays explicit

Alternatives considered:

- documenting only in chat
- updating docs only occasionally

Consequence:

Future work should keep `docs/progress.md` and `docs/decision-log.md` updated whenever there is meaningful progress or a relevant technical decision.
