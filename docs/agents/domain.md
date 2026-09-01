# Domain Documentation Convention

## Model

Use a single repository context by default.

- `CONTEXT.md` is the first-read summary of repository purpose, domain boundaries, and durable constraints.
- `docs/adr/` contains individual architectural decision records.

Do not create multiple context files merely because the repository has multiple directories. Split context only when independent domains or applications have materially different terminology, constraints, ownership, or architecture.

## Consumer rules

Agents and contributors should:

1. Read `CONTEXT.md` before domain-sensitive or architectural work.
2. Read relevant ADRs before changing an established architectural decision.
3. Update `CONTEXT.md` when high-level repository context changes.
4. Add an ADR when a durable architectural choice has meaningful alternatives or consequences.
5. Avoid duplicating the same domain rule across multiple instruction files.
