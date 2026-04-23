# DPI

A spec-driven process for software work. Three skills, three artifacts, one discipline: **design before build, build against the plan.**

## The process

```
Idea ──/discover──> Spec ──/prepare──> Plan ──/implement──> Code
```

| Step | Skill | Input | Output |
|------|-------|-------|--------|
| **D**iscover  | `/discover <idea>`  | An idea         | `.process/initiatives/<slug>/<slug>.md` |
| **P**repare   | `/prepare <slug>`   | Initiative spec | `.process/initiatives/<slug>/plans/1-<name>.md` |
| **I**mplement | `/implement <slug>` | Spec + plan     | Code on `initiative/<slug>` branch |

Each skill stays in its lane. `/discover` never writes plans or code. `/prepare` never writes code. `/implement` never rewrites specs or plans.

## Example

You have an idea: *"Add a dark mode toggle."*

**1. Discover**

```
/discover add a dark mode toggle
```

Claude challenges the idea (persist across sessions? follow system preference? scope of themed surfaces?) and writes `.process/initiatives/dark-mode-toggle/dark-mode-toggle.md`:

```markdown
# Initiative: Dark Mode Toggle

## Need
Users want a dark interface. Only light is available today.

## Done When
- Toggle in Settings > Appearance switches theme live
- Preference persists across sessions
- Respects `prefers-color-scheme` on first load

## Approach
CSS variable swap driven by a `data-theme` attribute on `<html>`.

## Out of Scope
- Per-component theme overrides
- Additional accent colors
```

**2. Prepare**

```
/prepare dark-mode-toggle
```

Claude reads the spec, explores the codebase, and writes a numbered, file-specific plan at `.process/initiatives/dark-mode-toggle/plans/1-theme-toggle.md`.

**3. Implement**

```
/implement dark-mode-toggle
```

Claude checks out `initiative/dark-mode-toggle` from `main`, works through the plan step by step, and flips `PROGRESS.md` to *In Progress*. Ship however your team normally ships — DPI stops at "code on a branch."

## Install

Copy these into any repo:

```
.claude/skills/discover/
.claude/skills/prepare/
.claude/skills/implement/
.process/
```

Then ensure the repo has a `main` branch. That's it — no dependencies, no language assumptions.

## What DPI is not

- **Not a PR workflow.** Delivery — pull requests, review, merge, release — varies per team and is deliberately out of scope.
- **Not a project manager.** `PROGRESS.md` is a flat file you edit by hand. No dashboard, no tickets, no integrations.
- **Not a framework.** Three markdown skills and a directory layout. That's the whole thing.

## Why

Spec-first work trades a little planning time up front for fewer mid-implementation reversals, tighter scope, a durable trail of *why* (not just *what*), and AI agents that stay on rails because the rails are written down.

DPI is the smallest version of that discipline that still works.
