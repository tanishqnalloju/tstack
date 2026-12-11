---
name: tstack-handoff
description: "Write a standard brief for passing work between agents or people (goal, context, files, done criteria, what not to touch) and check what comes back. Use for subagents, other bots, or end of day."
---

# tstack-handoff

Borrowed from: pstack `principle-minimize-reader-load` and `ketchup`, gstack `pair-agent` and `spec --execute` (fresh worker with a full brief).

## Output
`handoffs/<date>-<slug>.md`, written from `templates/HANDOFF.md` in the tstack repo ([on GitHub](https://github.com/tanishqnalloju/tstack/blob/main/templates/HANDOFF.md)).

## Writing a handoff
The receiver has no chat history. Include:
1. **Goal:** one sentence, plus the unit ID from PLAN.md.
2. **Why it matters:** one line.
3. **Context:** links to SPEC.md, PLAN.md, relevant LEDGER.md rows. Summaries, not dumps.
4. **Scope:** files and dirs it may change; files it must not touch.
5. **Done criteria:** the checks that prove it, copied from PLAN.md.
6. **Return format:** what to send back (diff or branch, evidence, open questions, ledger rows to add).
7. **Limits:** time or budget cap, and actions that need approval (pushing, sending, deleting, spending).

## Receiving results
1. Check each done criterion against the returned evidence. Missing evidence = not done.
2. Check scope: diff touches only allowed files.
3. Add the returned rows to LEDGER.md and close or reopen the unit.

## Catching up a human
Use the same file, short: what changed, what is decided, what needs their call (each with just enough context to decide). Plain sentences.

## Rules
- If you'd need to explain it out loud, it belongs in the brief.
- One handoff per unit. Don't bundle unrelated work.
