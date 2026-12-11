---
name: tstack-handoff
description: "Write a standard brief for passing work between agents or people (goal, context, files, done criteria, what not to touch) and check what comes back. Use for subagents, other bots, or end of day."
---

# tstack-handoff

Borrowed from pstack `principle-minimize-reader-load` and `ketchup`, and from gstack `pair-agent` and `spec --execute` (a fresh worker with a full brief).

## Output
Write `handoffs/<date>-<slug>.md` from `templates/HANDOFF.md` in the tstack repo ([on GitHub](https://github.com/tanishqnalloju/tstack/blob/main/templates/HANDOFF.md)).

## Writing a handoff
The receiver has no chat history. Include these parts.
1. **Goal.** Write one sentence, plus the unit ID from PLAN.md.
2. **Why it matters.** Write one line.
3. **Context.** Link to SPEC.md, PLAN.md, and the relevant LEDGER.md rows. Write summaries, not dumps.
4. **Scope.** List the files and dirs the receiver may change, and the files it must not touch.
5. **Done criteria.** Copy the checks that prove the work, from PLAN.md.
6. **Return format.** Say what to send back, such as the diff or branch, the evidence, open questions, and ledger rows to add.
7. **Limits.** Give the time or budget cap, and list actions that need approval, such as pushing, sending, deleting, and spending.

## Receiving results
1. Check each done criterion against the returned evidence. If evidence is missing, the work is not done.
2. Check the scope. The diff must touch only allowed files.
3. Add the returned rows to LEDGER.md, and close or reopen the unit.

## Catching up a human
Use the same file, kept short. Say what changed, what is decided, and what needs their call, and give each item just enough context to decide. Use plain sentences.

## Rules
- If you would need to explain it out loud, it belongs in the brief.
- Write one handoff per unit. Don't bundle unrelated work.
