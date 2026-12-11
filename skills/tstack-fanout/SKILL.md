---
name: tstack-fanout
description: "Send independent plan units to parallel subagents with strict briefs and collect results plus evidence. Swarm mode for coverage, arena mode for competing attempts."
---

# tstack-fanout

Borrowed from: pstack `swarm` (fan out, drain, one report) and `arena` (N candidates, pick a base, graft the best of the rest), `principle-separate-before-serializing-shared-state`.

## When
Units marked `parallel-ok` in PLAN.md with no shared files, or exploratory work where several angles help.

## Modes
- **swarm:** different units or angles, one worker each. Merge into one report.
- **arena:** same task, N workers (2 to 4). Score against the spec's acceptance checks, pick a base, graft the strongest parts of the others.

## Steps
1. Pick units. Confirm no two workers write the same file. If they must, serialize that part.
2. Write one brief per worker with tstack-handoff (HANDOFF.md template). Include: goal, files allowed, files forbidden, done criteria, evidence to return, time/budget cap.
3. Launch workers. Each works on its own branch or worktree.
4. Drain: wait for all, or the cap. Don't start reading half-done work.
5. Check each result with tstack-verify against its done criteria. Reject results without evidence.
6. Merge one at a time, running checks after each. Update LEDGER.md per unit.
7. Report: one table (worker, unit, result, evidence, merged?) plus anything surprising.

## Rules
- The main thread keeps summaries, not raw worker output.
- Fewer, well-briefed workers beat many vague ones. Default to 3.
- A failed worker is data: log why in LEDGER.md before retrying.
