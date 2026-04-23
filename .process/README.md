# DPI — Discover · Prepare · Implement

A spec-driven process for software work. Three steps, three artifacts, one discipline: **design before build, build against the plan.**

## Workflow

```
Idea ──/discover──> Initiative spec ──/prepare──> Plan ──/implement──> Code
```

| Step | Skill | Input | Output |
|------|-------|-------|--------|
| Discover | `/discover <idea>` | Idea description | `initiatives/<slug>/<slug>.md` |
| Prepare  | `/prepare <slug>`  | Initiative slug  | `initiatives/<slug>/plans/<n>-<name>.md` |
| Implement | `/implement <slug>` | Initiative slug | Code on `initiative/<slug>` branch |

Each skill produces exactly one kind of artifact and refuses to cross lanes: `/discover` never writes plans or code, `/prepare` never writes code, `/implement` never rewrites specs or plans.

## Structure

```
.process/
  README.md          — this file
  PROGRESS.md        — current status and decisions log
  initiatives/
    _TEMPLATE.md     — spec template
    <slug>/
      <slug>.md      — initiative spec (Need / Done When / Approach / Out of Scope / Notes)
      plans/
        1-<name>.md  — implementation plan (add more for multi-phase work)
  archive/           — completed initiatives (moved here manually after delivery)
```

## Conventions

- Read `PROGRESS.md` before starting work.
- Each initiative is a directory under `initiatives/` named with a kebab-case slug.
- Initiatives move through **Not Started → In Progress → Complete**.
- Plans are numbered by phase: `1-<name>.md`, `2-<name>.md`, …
- When work is delivered and accepted, move the initiative directory under `archive/` and mark it Complete in `PROGRESS.md`.

## Requirements

- `/implement` creates a git branch `initiative/<slug>` from `main`. A git repo with a `main` branch must exist.
- Shipping — PRs, review, merge, close — is intentionally **out of scope**. DPI covers design and build; delivery workflow varies per team and is layered on top.

## Why this exists

DPI separates **design work** from **delivery hygiene**. The three skills codify the creative part: framing the problem rigorously, planning against the current codebase, and building against the plan without drift. Everything else (PR conventions, review gates, release processes) is deliberately left to the team.
