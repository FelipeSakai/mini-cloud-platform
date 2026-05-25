# Study Workflow

This project is a study-first repository.

## Core Behavior

- Always explain what part of the roadmap the work belongs to.
- Always explain the motivation behind non-trivial changes.
- Prefer explicit tradeoffs over short unexplained answers.
- Optimize for understanding the system, not only for speed.

## Documentation Discipline

When making meaningful progress, update these files before finishing the task:

- `docs/progress.md`
- `docs/decision-log.md`

`docs/progress.md` should answer:

- where we are now
- what was completed
- what is in progress
- what comes next

`docs/decision-log.md` should capture:

- what decision was made
- why it was made
- what alternatives were considered
- what consequence the decision has on the next steps

## Communication Style

- Treat the user as someone studying architecture and implementation flow.
- Explain the reason for each important tool, file, module, or structural choice.
- If a change is intentionally minimal, say why that is better than a larger abstraction.
- If there are multiple valid approaches, state your recommendation and the reason.

## Execution Style

- Prefer small vertical slices over broad unfinished setup.
- Keep the current phase visible in both conversation and docs.
- Do not let docs drift behind the code.
- If a task changes the plan, update the roadmap context in `docs/progress.md`.
