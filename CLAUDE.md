# CLAUDE.md

This repo hosts **DPI** — a reusable, spec-driven process for software work. Three skills, three artifacts, one discipline: design before build, build against the plan.

## What's here

```
.claude/skills/
  discover/    — /discover: idea → initiative spec
  prepare/     — /prepare:  spec → implementation plan
  implement/   — /implement: spec + plan → code on initiative/<slug> branch

.process/
  README.md    — process overview and conventions
  PROGRESS.md  — status tracker and decisions log
  initiatives/ — one directory per initiative, with spec + plans/
  archive/     — completed initiatives (move here manually after delivery)
```

## Workflow

```
Idea ──/discover──> Initiative spec ──/prepare──> Plan ──/implement──> Code
```

See `.process/README.md` for the full workflow, file layout, and conventions.

## Adopting DPI in another repo

DPI is designed to be copied. To apply it to another project:

1. Copy `.claude/skills/{discover,prepare,implement}/` into that project's `.claude/skills/`.
2. Copy `.process/` (empty `PROGRESS.md`, `initiatives/_TEMPLATE.md`, `README.md`).
3. Ensure the target repo has a git `main` branch (required by `/implement`).

That's it — no other dependencies, no language assumptions.

## Scope

DPI intentionally covers **design and build only**. Delivery — PRs, review, merge, release — varies per team and is deliberately not bundled. Layer your own PR/review/close workflow on top as needed.
