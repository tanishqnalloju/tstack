---
name: tstack-checkpoint
description: "Save and resume working state in CHECKPOINT.md so a fresh agent or session continues with no chat history. Use before context fills, at session end, or when resuming."
---

# tstack-checkpoint

Borrowed from: gstack `context-save` / `context-restore`, pstack `recall` and `principle-guard-the-context-window`.

## Save
Write `CHECKPOINT.md` (overwrite; the ledger keeps history):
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

Save when: context is roughly 70% used, before handing off, before a risky operation, at session end.

## Restore
1. Read CHECKPOINT.md, then PLAN.md, then the last 20 rows of LEDGER.md.
2. Check reality matches: `git status`, branch, tests on the current unit. Note any drift as a ledger row.
3. Give a current-state brief of 3 to 5 lines, then continue the "next action". Do not re-ask the user things already answered in the files.

## Rules
- A checkpoint must let a stranger continue. Test it: could a new agent act on it without asking anything?
- Keep raw output out. Summaries and paths only.
