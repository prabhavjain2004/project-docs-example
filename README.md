# project-docs-example

Structured project documentation for AI coding agents, shown with a generic restaurant POS.

A documentation set for a multi-tenant restaurant POS with table QR ordering. It contains **documents only, no application code**, so every task in `docs/progress.md` is Not Started.

It is a trimmed, generic version of the structure used on a real project.

**Read the article:** [Documentation Is Architecture: How I Structure Projects for AI Coding Agents](https://www.prabhavjain.tech/under-the-hood/documentation-is-architecture)

## Read it in this order

1. [CLAUDE.md](CLAUDE.md): what the agent sees first
2. [docs/glossary.md](docs/glossary.md): shared words
3. [docs/prd.md](docs/prd.md): what we are building and why
4. [docs/hld/00-index.md](docs/hld/00-index.md): design decisions and reasons
5. [docs/tech_approach/00-index.md](docs/tech_approach/00-index.md): how it is built
6. [docs/ui_ux/00-index.md](docs/ui_ux/00-index.md): how it looks and behaves
7. [docs/progress.md](docs/progress.md): the work list

## One feature, traced end to end

The same number means the same topic everywhere. Topic `4.6` is table sessions:

| ID | File | Says |
|---|---|---|
| `PRD_4.6.3` | [prd.md](docs/prd.md) | A table can have only one open session |
| `HLD_4.6.2` | [phase-4-ordering.md](docs/hld/phase-4-ordering.md) | The database enforces it, and why |
| `Tech_4.6.2` | [phase-4-ordering.md](docs/tech_approach/phase-4-ordering.md) | Partial unique index and create-or-join |
| `UX_4.6.1` | [phase-4-ordering.md](docs/ui_ux/phase-4-ordering.md) | What a second guest sees |
| Task `4.6` | [progress.md](docs/progress.md) | The work, and how we know it is done |

Try asking an agent: *"Implement task 4.6."*

## Adapting it

Copy the structure, not the decisions. A small project may need only `CLAUDE.md`, `docs/prd.md`, `docs/progress.md` and `docs/braindump.md`.
