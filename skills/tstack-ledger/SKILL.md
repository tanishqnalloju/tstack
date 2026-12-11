---
name: tstack-ledger
description: "Keep a running progress and decision log in LEDGER.md, updated after every unit, so the task state never lives only in chat. Use for any task longer than a few steps."
---

# tstack-ledger

Borrowed from: pstack `show-me-your-work` (decision trail: what, why, evidence, result), gstack `learn` (persisted learnings).

## Output
`LEDGER.md`. Start from `templates/LEDGER.md` in the tstack repo ([on GitHub](https://github.com/tanishqnalloju/tstack/blob/main/templates/LEDGER.md)).

## Format
Two tables:

**Units**, one row per PLAN.md unit:
`| ID | Unit | Status | Owner | Evidence | Updated |`
Status is one of `todo`, `doing`, `blocked`, `verify`, `done`, `dropped`.

**Log**, append-only, one row per event:
`| Time | Type | What | Why | Evidence | Result |`
Type is one of `decision`, `progress`, `blocker`, `replan`, `finding`.

## When to write
- When you start a unit, set its status to `doing`.
- When you finish a unit, set its status to `verify`. Set it to `done` only after tstack-verify with evidence (command, test name, path, link).
- For any non-obvious choice, add a `decision` row.
- When anything stops you, add a `blocker` row with what would unblock it.
- Before context gets tight, write first and then continue.

## Rules
- Evidence is concrete: a command and its key output, a file path, a commit hash. "Looks good" is not evidence.
- Never rewrite log history; correct with a new row.
- Keep rows one line. Long notes go in `notes/<id>.md` and are linked.
- The ledger is what a reviewer reads after stepping away. Write for them.
