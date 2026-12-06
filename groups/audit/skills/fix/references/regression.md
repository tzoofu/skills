# Regression Check

Analyzes what changed in this session or branch and produces:
1. A **manual testing board** — exact steps to verify the change works and nothing regressed
2. A **Playwright test plan** — numbered scenarios ready to be turned into test code

## Step 0: Delegate to the agent (if available)

If the `regression-check` agent is installed (`.claude/agents/regression-check.md` in the current repo), delegate the entire workflow to it via the `Task` tool with the inputs below. The agent returns a single report — print it. Skip the remaining steps.

If the agent is NOT available, execute the steps below inline.

## Step 1: Get the diff

Diff the current branch against the repo's default branch (`git diff <base>...HEAD --stat`).
For uncommitted work, use `git diff HEAD --stat` plus the untracked files from `git status`.

## Step 2: Map files to flows

Work out the affected screens, endpoints and jobs from this project's own files: follow who
imports each changed file up to its entry points.

## Step 3: Identify regression paths

For each affected flow, list what ELSE could break — shared helpers, downstream consumers, API contracts.

## Step 4: Generate Manual Testing Board

Output a markdown checklist grouped by area:

```
## Manual Testing Board

### [Area name]
- [ ] [URL or entry point] → [Action] → [Expected result]
- [ ] ...

### Regression checks
- [ ] ...
```

Be specific: include exact URLs, button labels, and observable outcomes.

## Step 5: Generate Playwright Test Plan

Output numbered scenarios:

```
## Playwright Test Plan

### Scenario N: [Name]
Entry: [URL]
Steps:
  1. [action] → [expected]
  2. ...
Key assertions: [what must be true at the end]
```

Cover both the happy path and the most likely regression.
