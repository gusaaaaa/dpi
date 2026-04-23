---
name: prepare
description: Create an implementation plan from an initiative spec
---

Read an initiative spec and produce a step-by-step implementation plan.

**This skill produces ONLY a plan document in `.process/initiatives/<slug>/plans/<n>-<name>.md`. It NEVER writes code or modifies initiative files.**

## Input

The user provides an initiative slug: `/prepare <slug>`.
If no argument is given, list available initiatives from `.process/initiatives/` (each subdirectory is an initiative) and ask the user to pick one.

## Workflow

### 1. Read the Initiative

Read `.process/initiatives/<slug>/<slug>.md`. If the directory doesn't exist, list available initiatives and ask the user which one they meant.

### 2. Deep Research

Go beyond the initiative's overview and explore the codebase in detail:

1. **Read all referenced files** — every module, interface, type, or test the initiative names
2. **Trace call paths** — follow function calls and data flow across modules
3. **Study existing patterns** — find similar implementations already in the codebase to follow as templates
4. **Identify test patterns** — find existing tests to understand naming, setup, and assertion styles
5. **Check dependencies** — confirm any libraries the plan relies on are already available in the project

Use the `Explore` subagent for broad searches. Use `Grep` and `Glob` for targeted lookups.

### 3. Write the Plan

Create `.process/initiatives/<slug>/plans/` if it doesn't exist, then write `.process/initiatives/<slug>/plans/<n>-<name>.md` (numbered by phase):

```markdown
# Plan: <Initiative Name> — Part <n>: <Name>

Initiative: ../<slug>.md
Depends on: <previous-plan>.md  (omit if this is the first plan)

## Overview

One paragraph summarizing what will be built and the approach.

## File Changes

List every file that will be created or modified, grouped by module:

### <module>
- `path/to/file` — what changes (new file / modify / delete)
- ...

## Steps

Numbered, ordered implementation steps. Each step should:
- Be small enough to implement and test independently
- Reference specific files, functions, and classes
- Include the test(s) to write or run for verification

### Step 1: <title>
<what to do, specifically>

**Files**: `path/to/file`
**Test**: how to verify this step
**Verify**: the project's test/build command for the relevant area

### Step 2: <title>
...

## Verification

How to confirm the full implementation is correct:
- Test commands to run
- Manual checks if applicable

## Deferred Items

Anything explicitly out of scope that might come up during implementation.
```

### 4. Confirm

After writing:

1. Read the file back to verify it was written correctly
2. Present a summary: step count, key implementation decisions, anything tricky
3. Ask the user if they want any changes before implementation

## Rules

- **Never write code** — this skill produces plans only
- **Be specific** — reference exact function names, file paths, line numbers. A plan that says "update the handler" is useless; one that says "add a route in `web/app.py:35` for `/api/topics/merge`" is actionable.
- **Follow existing patterns** — find how similar work was done before and plan to follow the same structure
- **Order matters** — steps should build on each other
- **Check existing plans** — if plans already exist in `.process/initiatives/<slug>/plans/`, show them and ask the user if they want to add a new phase, revise an existing plan, or start fresh
