---
name: tstack-plan
description: "Break an approved spec into ordered, independently verifiable units with dependencies and stop rules, saved as PLAN.md. Use after tstack-spec or for any multi-step task."
---

# tstack-plan

Borrowed from: pstack `principle-sequence-verifiable-units` and `figure-it-out`, gstack `autoplan` (review lenses) and `eval-plan` (stop rules set in advance).

## Output
`PLAN.md`. Start from `templates/PLAN.md` in the tstack repo ([on GitHub](https://github.com/tanishqnalloju/tstack/blob/main/templates/PLAN.md)). Seeds `LEDGER.md` with one row per unit.

## Steps
1. Read SPEC.md. Every acceptance check must map to at least one unit.
2. **Decompose.** Cut the work into units. A good unit:
   - ends in a state you can verify (test passes, command output, screenshot);
   - fits one agent session (roughly under an hour of agent work);
   - touches a small, named set of files;
   - can be reverted alone.
3. **Order.** Put foundations and risky spikes first. Mark dependencies (`U3 needs U1`). Mark units with no shared files as `parallel-ok` for tstack-fanout.
4. **Stop rules.** Write them before starting: when to halt and re-plan (e.g. two units fail verify, a spike disproves an assumption, budget hit).
5. **Review lenses.** Read the plan once each as: eng (is it buildable, are failure modes covered), product (does it deliver the goals), operator (can it be deployed and rolled back). Fix gaps, note decisions.
6. Write PLAN.md and create LEDGER.md rows (status `todo`).

## Rules
- No unit without a verify step. If you cannot say how to check it, split it or spike it.
- Re-planning is normal: edit PLAN.md, bump its revision, and log why in LEDGER.md.
- Keep the plan the single source of truth for scope. Work not in the plan goes in "Parking lot", not done silently.
