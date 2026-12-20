---
name: all
description: "Run the whole audit on your own project in one go: /audit:detangle first (restructure without behavior changes, local checkpoint commits, plan approval), then /audit:fix (scan, fix the verified safe findings, leave them uncommitted), then one combined report. Add --dry to only report. Use when you want both structure and quality fixed in one pass; for a third-party repo use /audit:vet."
argument-hint: <path — optional, defaults to the whole repo; add --dry to report without changing anything>
allowed-tools: Agent, AskUserQuestion, Read, Edit, Write, Bash, Grep, Glob, mcp__playwright__browser_navigate, mcp__playwright__browser_click, mcp__playwright__browser_snapshot, mcp__playwright__browser_resize, mcp__playwright__browser_tabs, mcp__datadog-mcp__search_datadog_rum_events, mcp__datadog-mcp__aggregate_rum_events, mcp__plugin_vercel_vercel__aggregate_pageviews, mcp__plugin_vercel_vercel__get_observability_schema, mcp__plugin_vercel_vercel__create_observability_query, mcp__expo-mcp__observe_metrics, mcp__expo-mcp__observe_metrics_summary
disable-model-invocation: true
effort: high
---

# All: Detangle → Fix → One Report

Input: `$ARGUMENTS`. This skill only sequences two sibling skills: read `../detangle/SKILL.md`
and `../fix/SKILL.md` (relative to this file) and follow them. Paths inside each file are
relative to that file's own folder; give agents absolute paths. Never push, deploy or touch
production.

Detangle runs first because it needs a clean tree and leaves one (its steps are local checkpoint
commits). Fix runs second and leaves its changes uncommitted for review.

## Step 0: Parse

- Scope = the path in `$ARGUMENTS`, or the whole repo. `--dry` (or "dry run") → dry mode.
- If the argument describes a problem instead of naming a path, tell the user to run
  `/audit:fix <description>` and stop.

## Step 1: Detangle

**Full run:** follow detangle Steps 0–8 on the scope, its approval gates included. Where
detangle's Step 0 would stop:

- Uncommitted changes → ask with `AskUserQuestion`: commit or stash first and continue, or skip
  detangle. Never commit, stash or revert the user's work yourself.
- Red baseline → skip detangle and record why; fix still runs.

If the user cancels the plan, or detangle stops at a red gate, record that and go on to Step 2.

**Dry:** detangle Steps 1–2 only, without the clean-tree check: show the coupling map and the
proposed plan, don't ask for approval, edit and commit nothing.

## Step 2: Fix

Follow fix Steps 0–6 on the same scope as a full run, or in `--dry` mode. Its baseline is the
tree detangle left. Hold its Step 6 report for Step 3 and drop its closing pointer to
`/audit:detangle`.

## Step 3: Report

One report, briefly:

- **Detangle**: the Step 8 summary tables and checkpoint commit SHAs, or why it was skipped or
  stopped. Dry: the proposed plan.
- **Fix**: Fixed, Needs you, checks before → after, anything not scanned or not verified.
- **Test checklist**: fix's checklist, plus one line per detangle area worth clicking through.
- Reminder: detangle's commits are local and fix's changes are uncommitted; squash the commits
  with `/git:squash` (needs the `git` plugin installed).
