---
name: tstack-fanout
description: "Send independent plan units to parallel subagents with strict briefs and collect results plus evidence. Swarm mode for coverage, arena mode for competing attempts."
---

# tstack-fanout

Borrowed from pstack `swarm` (fan out, drain, one report), `arena` (N candidates, pick a base, graft the best of the rest), and `principle-separate-before-serializing-shared-state`.

## When
Use it for units marked `parallel-ok` in PLAN.md that share no files, or for exploratory work where several angles help.

## Modes
- **Swarm.** Give each worker a different unit or angle, then merge the results into one report.
- **Arena.** Give 2 to 4 workers the same task. Score each result against the spec's acceptance checks, pick a base, and graft the strongest parts of the others into it.

## Steps
1. Pick the units. Confirm that no two workers write the same file. If they must, run that part one worker at a time.
2. Write one brief per worker with tstack-handoff, using the HANDOFF.md template. The brief includes the goal, the files allowed, the files forbidden, the done criteria, the evidence to return, and the time or budget cap.
3. Launch the workers. Each worker works on its own branch or worktree.
4. Wait for all workers, or for the cap. Don't start reading half-done work.
5. Check each result with tstack-verify against its done criteria. Reject results without evidence.
6. Merge one result at a time, and run the checks after each merge. Update LEDGER.md for each unit.
7. Report one table with the worker, unit, result, evidence, and whether it was merged, plus anything surprising.

## Rules
- The main thread keeps summaries, not raw worker output.
- Fewer, well-briefed workers beat many vague ones. The default is 3.
- A failed worker is data. Log why it failed in LEDGER.md before you retry.
