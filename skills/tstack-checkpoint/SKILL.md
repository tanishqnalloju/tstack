---
name: tstack-checkpoint
description: "Save and resume working state in CHECKPOINT.md so a fresh agent or session continues with no chat history. Use before context fills, at session end, or when resuming."
---

# tstack-checkpoint

Borrowed from gstack `context-save` and `context-restore`, and from pstack `recall` and `principle-guard-the-context-window`.

## Save
Write `CHECKPOINT.md`. Overwrite the old one, because the ledger keeps history. Use this shape.
```
# Checkpoint <timestamp>
## Goal (one line, link SPEC.md)
## Where we are (current unit, status from LEDGER.md)
## What I was doing (exact next action, file and line if relevant)
## Working state (branch, uncommitted changes, running processes, env)
## Open questions / blockers
## Don't redo (things tried that failed, with why)
## Read first (3 to 6 files, in order)
```
Then commit or stash work in progress so the state is reproducible.

Save a checkpoint when context is roughly 70% used, before handing off, before a risky operation, and at session end.

## Restore
1. Read CHECKPOINT.md, then PLAN.md, then the last 20 rows of LEDGER.md.
2. Check that reality matches the files. Look at `git status`, the branch, and the tests on the current unit. Note any drift as a ledger row.
3. Give a current-state brief of 3 to 5 lines, then continue the "next action". Do not re-ask the user things that the files already answer.

## Rules
- A checkpoint must let a stranger continue. To test it, ask whether a new agent could act on it without asking anything.
- Keep raw output out. Write summaries and paths only.
