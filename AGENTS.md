# Agent Instructions

This repository uses lightweight, reusable engineering conventions so human and AI contributors can work from the same source of truth.

## Working rules

- Read `CONTEXT.md` before making architectural or domain-sensitive changes.
- Record durable architectural decisions under `docs/adr/`.
- Use GitHub Issues for work that should be tracked beyond the current session.
- Keep implementation changes scoped to the issue or request being worked on.
- Do not claim tests, builds, deployments, or repository mutations succeeded unless they were actually verified.

## Agent skills

- Issue tracking: follow `docs/agents/issue-tracker.md`.
- Domain documentation: follow `docs/agents/domain.md` and read `CONTEXT.md`.
- Architectural decisions: use `docs/adr/` for durable decisions.
