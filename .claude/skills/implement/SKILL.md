---
name: implement
description: Implement an initiative from its spec and plan
---

Implement an initiative, working from its spec and plan on a dedicated branch.

## Input

The user provides an initiative slug: `/implement <slug>`.
If no argument is given, list available initiatives from `.process/initiatives/` (each subdirectory is an initiative) and ask the user to pick one.

## Workflow

### 1. Load the Initiative

Read `.process/initiatives/<slug>/<slug>.md`. If it doesn't exist, list available initiatives and ask.

### 2. Check for Plans (mandatory gate)

Look for plans in `.process/initiatives/<slug>/plans/`.

- **Plans exist** — read them and proceed to branch setup.
- **No plans** — use `AskUserQuestion` to ask the user: "No implementation plans found for this initiative. Would you like to run `/prepare <slug>` first, or implement directly from the initiative spec?" **Always ask — never silently skip this step.** Only proceed without a plan if the user explicitly confirms.

### 3. Branch Setup

1. Run `git status --porcelain` to check for uncommitted changes. If dirty, ask the user how to proceed (stash, commit, or abort).
2. Derive the branch name: `initiative/<slug>`.
3. Check if the branch already exists:
   - **Exists and is current** — report it, continue.
   - **Exists but not current** — checkout: `git checkout initiative/<slug>`.
   - **Does not exist** — create from main: `git checkout -b initiative/<slug> main`.

### 4. Implement

Follow the plan's steps in order (or the initiative's Done When criteria if no plan):

- Run tests and verify at each step
- Do not move past a step until it works
- Keep commits granular: one per logical step when possible

### 5. Verify

After all steps are complete:

- Run the plan's Verification section (or run any existing tests + manual verification)
- Confirm the initiative's Done When criteria are satisfied

### 6. Update Progress

Update `.process/PROGRESS.md`:
- Set the initiative's status to "In Progress"

Status stays "In Progress" until the work is delivered and accepted by whatever the team's delivery process is (PR merge, deploy, handoff, etc.). DPI does not own that step — move the initiative to Complete manually and archive the directory under `.process/archive/<slug>/` when the time comes.

## Rules

- **Explicit target required** — never auto-infer which initiative to work on
- **Plan gate is mandatory** — always check for a plan and always ask the user if none exists. Never silently proceed without a plan.
- **Never skip a failing test** — fix it before proceeding
- **Keep commits granular** — one per logical step when possible
- **Initiative + plan are read-only** — never modify them during implementation. If the plan is wrong, tell the user and ask whether to update the plan or adapt.
- **Branch from main** — always create new initiative branches from `main`
- **Dirty tree = ask first** — never stash or discard without user confirmation
