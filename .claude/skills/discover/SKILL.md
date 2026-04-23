---
name: discover
description: Turn an idea into a well-defined initiative spec
---

Analyze a feature idea, challenge it through discussion, and produce an initiative spec.

**This skill produces ONLY an initiative document in `.process/initiatives/<slug>/<slug>.md`. It NEVER writes code, plans, or modifies PROGRESS.md beyond adding the status row.**

## Input

The user provides an idea as the argument: `/discover <idea description>`.
If no argument is given, use `AskUserQuestion` to ask the user to describe their idea.

## Workflow

### 1. Understand the Idea

Parse the idea and restate it in one sentence to confirm understanding.

### 2. Research Current State

Gather context to understand what exists and what the idea would touch:

1. **Read project docs** — `CLAUDE.md` (if present) for architecture and conventions
2. **Read progress** — `.process/PROGRESS.md` to understand completed and upcoming work
3. **Check existing initiatives** — `ls .process/initiatives/` to see if this is already covered
4. **Explore the codebase** — Use `Grep`, `Glob`, and the `Explore` subagent to find:
   - Which modules are affected
   - What interfaces would need to change
   - What tests exist for the affected areas
   - Whether anything similar already exists or was partially started

### 3. Present Analysis

Share findings with the user:

```
**Idea**: <one-sentence restatement>

**Affected areas**:
- <module>: <what changes>
- ...

**Current state**: <what exists today that's relevant>

**Scope assessment**: <small / medium / large>
```

### 4. Challenge the Idea

Ask the user 2–4 probing questions using `AskUserQuestion`. The goal is to refine the idea, not block it. Good challenges include:

- **Alternatives**: "Have you considered X instead?"
- **Edge cases**: "What should happen when...?"
- **Scope**: "This touches N areas. Should we limit the first iteration to...?"
- **Dependencies**: "This needs X to exist first. Should we include that?"
- **Trade-offs**: "Option A is simpler but less flexible. Option B is more powerful but adds complexity to..."

Ask the most important 2–4 in a single `AskUserQuestion` call, then follow up based on answers. Usually 1–2 rounds is enough.

### 5. Write the Initiative

Read `.process/initiatives/_TEMPLATE.md` for the format, then create the initiative directory and write `.process/initiatives/<slug>/<slug>.md`:

```bash
mkdir -p .process/initiatives/<slug>/plans
```

The spec should follow the template sections: **Need**, **Done When**, **Approach**, **Out of Scope**, **Notes**.

Add a **Notes** section only if there are design considerations or open questions worth capturing.

Reference existing initiatives in `.process/initiatives/*/<slug>.md` for calibration on depth and tone.

### 6. Update Progress

Add a row to the Active Initiatives table in `.process/PROGRESS.md` with status "Not Started".

### 7. Confirm

After writing:

1. Read the file back to verify it was written correctly
2. Present a summary: what was created, key decisions
3. Ask the user if they want any changes

## Rules

- **Never write code** — this skill produces initiative specs only
- **Never write plans** — use `/prepare` for that
- **Always challenge** — don't just transcribe the idea, improve it through discussion
- **Be opinionated** — suggest concrete designs rather than leaving everything abstract
- **Stay grounded** — reference actual module names, file paths, and existing code
- **Check for duplicates** — if an initiative already exists for this idea, suggest amending it instead
