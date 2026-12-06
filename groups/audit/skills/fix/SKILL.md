---
name: fix
description: "One command for fixing a project. With no argument or a path: scan for bugs, security holes, performance, design debt, RTL/accessibility, dependency and test-quality problems, fix the verified safe findings, list the rest, and give a test checklist. Add --dry to only report. With a description (broken button, slow page, duplicated logic, security scanner report): run that deeper workflow."
argument-hint: <path, or what's wrong — optional, defaults to the whole repo; add --dry to report without fixing>
allowed-tools: Agent, AskUserQuestion, Read, Edit, Write, Bash, Grep, Glob, mcp__playwright__browser_navigate, mcp__playwright__browser_click, mcp__playwright__browser_snapshot, mcp__playwright__browser_resize, mcp__playwright__browser_tabs, mcp__datadog-mcp__search_datadog_rum_events, mcp__datadog-mcp__aggregate_rum_events, mcp__plugin_vercel_vercel__aggregate_pageviews, mcp__plugin_vercel_vercel__get_observability_schema, mcp__plugin_vercel_vercel__create_observability_query, mcp__expo-mcp__observe_metrics, mcp__expo-mcp__observe_metrics_summary
disable-model-invocation: true
effort: high
---

# Fix: Scan → Verify → Fix → Report

Input: `$ARGUMENTS`. Never commit, push, deploy or touch production. All checklists and
workflows live in `references/` next to this file; give agents absolute paths.

## Step 0: Pick the mode

- **Empty, or a path** → full run: Steps 1–6 over that scope (default: the whole repo). Running
  the command is the approval for the safe fixes in Step 4, so don't stop to ask before them.
  With `--dry` (or "dry run") do Steps 1–3 and Step 6 only: edit nothing, list every finding
  with its proposed fix.
- **A description** → read the one matching file and follow it from its start, treating the
  description as its task. Its own approval gates apply. Then do Step 5.

| Description | Follow |
|---|---|
| A UI control doesn't work | `references/ui-bugs.md` |
| A bug or security worry | `references/bugs.md` |
| A security scanner report (file or pasted) | `references/scan-report.md` |
| Slow or laggy | `references/perf.md` |
| Duplicated logic, god classes, design drift | `references/solid.md` |
| RTL, Hebrew layout, accessibility | `references/rtl-a11y.md` (report only) |
| Looks generic or ugly, design review | `references/design-review.md` (report only) |
| Vulnerable or unused dependencies, AI leftovers | `references/deps-and-ai-code.md` |
| Weak or missing tests | `references/tests-quality.md` |
| Kotlin/Compose, Firebase or Next.js/Vercel checks | `references/stack-checks.md` |
| Is this third-party skill or plugin safe? | Tell the user to run `/audit:vet` and stop |
| What should I test? | `references/regression.md` (Step 5 only) |
| Messy folders, giant files | Tell the user to run `/audit:detangle` and stop |

## Step 1: Baseline

Read the project's conventions doc (CLAUDE.md or equivalent). Run its typecheck, lint, tests and
build, whichever exist, and record what already fails. Note the files `git status` shows as
modified: that is the user's work, so never revert, stash or reformat it.

## Step 2: Scan

Run read-only agents in parallel, one per area, each reading its checklist file:

| Area | Use from the file |
|---|---|
| Bugs and security | `references/bugs.md`: Step 1 partitioning, Step 2 brief and security checklist |
| Performance | `references/perf.md`: Step 4 checklist and Step 5 guardrails |
| Structure and design | `references/solid.md` and `../detangle/SKILL.md`: what counts as a violation |
| RTL and accessibility (UI projects) | `references/rtl-a11y.md` |
| Stack checks (Kotlin/Compose, Firebase, Next.js/Vercel: only what you detect) | `references/stack-checks.md` |
| Dependencies and AI leftovers | `references/deps-and-ai-code.md` |
| Test quality | `references/tests-quality.md` |
| Design review (UI projects, needs a running app) | `references/design-review.md` |

Agents report `file:line | what goes wrong | proposed fix` and edit nothing. Ignore the other
steps of those files: their approval gates, commits and report formats don't apply here. Skip
areas that don't apply. Large repo → split bugs and security into several agents.

## Step 3: Verify and sort

Re-read the code behind every finding and drop what you can't substantiate (`references/bugs.md`
Step 3). Never invent numbers. Sort what survives:

- **Fix now**: a real defect or clear improvement with one obvious, contained fix.
- **Needs you**: product or behavior decisions; database schema, migrations or security rules;
  auth flows; adding, removing or upgrading dependencies (CVE findings included: report the
  advised version, don't apply it); UI, RTL, accessibility or design changes (give 3–4 variants
  for each design finding); deleting or rewriting tests; deleting files; large refactors and
  folder moves; secrets that need rotating.

When unsure, it is **Needs you**.

## Step 4: Fix

Fix the **Fix now** items in this order: security, bugs, performance, small cleanups. Parallel
agents only on disjoint file sets. Add a test for each bug where the project has a test setup.
After each group run the Step 1 checks; if one newly fails, fix it or undo that edit by hand and
move the finding to **Needs you**.

## Step 5: Test checklist

If code changed, follow `references/regression.md` Steps 3–5 against your own changes (the
working-tree diff, not a branch diff). Add a line to the checklist for each RTL, accessibility or
design finding left in **Needs you**, naming the screen to check at desktop and mobile widths.

## Step 6: Report

Run all Step 1 checks again, then report briefly:

- **Fixed**: one line each, with file.
- **Needs you**: ranked by severity, with the decision required and your recommendation.
- Checks before → after, and anything not scanned or not verified.
- **Test checklist** from Step 5.

For folder reorganisation point to `/audit:detangle`.
