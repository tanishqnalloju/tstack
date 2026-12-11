---
name: tstack-ledger
description: "Keep a running progress and decision log in LEDGER.md, updated after every unit, so the task state never lives only in chat. Use for any task longer than a few steps."
---

# tstack-ledger

Borrowed from pstack `show-me-your-work` (a decision trail of what, why, evidence, and result) and from gstack `learn` (persisted learnings).

## Output
Write `LEDGER.md`. Start from `templates/LEDGER.md` in the tstack repo ([on GitHub](https://github.com/tanishqnalloju/tstack/blob/main/templates/LEDGER.md)).

## Format
The ledger has two tables.

The **Units** table has one row per PLAN.md unit.
`| ID | Unit | Status | Owner | Evidence | Updated |`
Status is one of `todo`, `doing`, `blocked`, `verify`, `done`, or `dropped`.

The **Log** table is append-only and has one row per event.
`| Time | Type | What | Why | Evidence | Result |`
Type is one of `decision`, `progress`, `blocker`, `replan`, or `finding`.

## When to write
- When you start a unit, set its status to `doing`.
- When you finish a unit, set its status to `verify`. Set it to `done` only after tstack-verify passes with evidence, such as a command, test name, path, or link.
- For any non-obvious choice, add a `decision` row.
- When anything stops you, add a `blocker` row with what would unblock it.
- Before context gets tight, write first and then continue.

## Rules
- Evidence is concrete. Use a command and its key output, a file path, or a commit hash. "Looks good" is not evidence.
- Never rewrite log history. Correct it with a new row.
- Keep each row to one line. Put long notes in `notes/<id>.md` and link them.
- A reviewer reads the ledger after stepping away. Write for that reviewer.
