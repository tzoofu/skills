---
name: review-spec
description: "Review a spec on the current branch (README, decisions, slices under a _spec folder) against the real code and its Jira ticket, report findings, then apply the approved fixes as staged edits."
argument-hint: "[TICKET_KEY]"
allowed-tools: Bash, Read, Edit, Grep, Glob, mcp__mcp-atlassian__jira_get_issue, ListAgents, SendMessage
disable-model-invocation: true
---

# Review Spec

Check a written spec before anyone builds from it. A spec is only good if every claim it makes about the code is true and every change it asks for traces to the ticket.

## Step 1: Read the spec

Find the spec files this branch adds:

```bash
git diff --name-only origin/dev...HEAD
```

Read every file: README, decisions, slices. Note each claim of the form "reads only", "writes only", "unchanged", "no deploy order", plus every `file:line` reference.

## Step 2: Read the ticket

Get the ticket key from the argument, or from the branch name. Read it with `jira_get_issue` (summary, description, acceptance criteria). List what the spec adds beyond the acceptance criteria.

## Step 3: Verify against the code

For each claim from Step 1, open the code and check it:

- Do the `file:line` references still point at what the spec says?
- When the change removes a check, middleware or default, list what it covered before and what is uncovered now. Is each uncovered input accepted in the spec, or missing from it?
- When a claim says "only X is read or written", follow the data to every consumer.
- Does the spec name the other callers and sibling routes that share the rule?

## Step 4: Check against the project rules

Read the rules that apply in `.claude/rules/`: testing, scope, rollout, same-rule-on-every-path. Ask:

- Can each test fail when the code under test is removed? If not, does the spec say how it is proven (a temporary break)?
- Does every slice trace to the ticket, or can it move to its own MR?
- Is a deploy order, env var or data step stated, or stated as not needed?

## Step 5: Report

Give a short list, most important first. For each finding: what is wrong, the evidence (`file:line`), and the proposed edit. Mark what is a developer decision (scope, accepted risk) apart from plain corrections. End with the question of which edits to apply.

## Step 6: Apply and stage

After approval, edit only the spec files. Then:

```bash
git add <spec folder>
git status -sb
```

Stage only. Commit and push when the user says so, then offer a one-line commit message starting with the ticket key.

## Step 7: Optional peer sessions

If the user names another session (planner, builder), find it with `ListAgents` and message it with `SendMessage`: to confirm intent, or to tell it which commit holds the fixes. Ask for a read-only answer. Never ask a peer to do something this session was denied.

## Task

$ARGUMENTS
