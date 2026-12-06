---
name: split-session
description: "Split one Claude Code session transcript (.jsonl) into two resumable sessions at a topic boundary, keeping a backup. Use when a session mixes unrelated work and each part should be resumable on its own."
argument-hint: "[path/to/session.jsonl]"
allowed-tools: Bash, Read, AskUserQuestion
disable-model-invocation: true
---

# Split Session

Turn one session file into two: the original keeps one part, a copy under a new session id keeps the other. Nothing is lost, unlike deleting messages.

Prefer this over hand-editing the `.jsonl`. If the user only wants messages removed (no copy), use a trim tool instead.

## Step 1: Resolve the session file

In order: an explicit `.jsonl` path in the argument, an `@`-mentioned path, then ask. Sessions live in `~/.claude/projects/<encoded-cwd>/<session-id>.jsonl`.

When the user describes the session by content ("the one where we sent Or the table"), find it by listing the newest files and printing the first real user messages of each. Several files can share an opening (a resumed or forked copy), so compare line counts and last-modified times before choosing.

## Step 2: List real user messages

A **real user message** is `type == "user"`, `message.content` is a string (or text blocks), not a `tool_result`, and does not start with `<`. Print `index  HH:MM(UTC)  first 80 chars` for all of them. Timestamps in the file are UTC; the user thinks in local time, so say which one you show.

## Step 3: Find the boundary

Look for the cleanest cut, best first:

1. A `/exit` (`<local-command-stdout>Catch you later!`) followed by a much later resumed turn. This is a natural seam: the next entry's `parentUuid` is the exit entry.
2. A large time gap between consecutive real messages.
3. A topic change the user names. Ask which message starts the second topic.

Find the boundary as a **line number** `B` in the file: everything before is part A, everything from `B` is part B. Line position is the only reliable way to place entries without a `uuid` (`last-prompt`, `file-history-snapshot`, `tools-used`, `mode`, `custom-title`).

Skill and command invocations show up as real-looking entries (`<command-message>…`, `Base directory for this skill…`). Put `B` at the start of the first entry of that turn, not in the middle of it.

## Step 4: Confirm with the user

Show the split in one table: message range, time range and topic for part A and part B. Then ask with `AskUserQuestion`:

- Which part stays in the original session.
- Whether the other part becomes a copy (default, recommended) or is just dropped.
- Whether the session is closed. Never rewrite a transcript a live Claude Code process is writing; if unsure, ask the user to `/exit` it first.

## Step 5: Backup, then write both files

```bash
cd <project-dir>
ORIG=<session-id>.jsonl
cp "$ORIG" "$ORIG.bak.$(date -u +%Y%m%dT%H%M%SZ)"
NEW=$(uuidgen | tr A-Z a-z)
```

```python
import json, sys
orig, new, B, keep_first = sys.argv[1], sys.argv[2], int(sys.argv[3]), sys.argv[4] == "A"
L = open(orig).read().splitlines()
A, B_ = [json.loads(x) for x in L[:B]], [json.loads(x) for x in L[B:]]
keep, copy = (A, B_) if keep_first else (B_, A)

def write(path, entries, sid=None):
    uuids = {d["uuid"] for d in entries if d.get("uuid")}
    for d in entries:
        if d.get("parentUuid") and d["parentUuid"] not in uuids:
            d["parentUuid"] = None
        if sid and "sessionId" in d:
            d["sessionId"] = sid
    open(path, "w").write("\n".join(json.dumps(d, ensure_ascii=False) for d in entries) + "\n")

write(orig, keep)
write(new + ".jsonl", copy, new)
```

Notes:

- The original is trimmed in place; the copy gets the new id. Line order is preserved.
- Both outputs are reparented, because whichever part is the suffix starts with an entry whose parent was cut away.
- Do not invent uuids or edit message bodies. Only cut, reparent and rewrite `sessionId`.
- On any failure, restore the original from the backup and stop.

## Step 6: Verify both files

For each file, re-parse every line and check:

- Every `parentUuid` of a chain entry exists in the same file (or is `null`).
- The last `last-prompt` has `leafUuid` present in the file and `lastPrompt` equal to the last real user message.
- Every `sessionId` equals the file's own id.
- Real-message counts add up to the original total (the skill and command wrapper entries can shift a message or two; explain any difference).

If a `last-prompt` is stale, set `leafUuid` to the last kept `user`/`assistant`/`system`/`attachment` uuid and `lastPrompt` to the last kept real user message.

## Step 7: Report

```
Original  <id>  <n> msgs  <topic>  (<time range>)
Copy      <new> <n> msgs  <topic>  (<time range>)
Backup    <path>
Resume    claude --resume <id>   |   claude --resume <new>
```

Mention that the session picker may still show the old combined title (cached label), and name any older partial copies of the same session you noticed but left untouched, so the user can delete them.

## Task

$ARGUMENTS
