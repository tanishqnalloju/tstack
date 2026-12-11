---
name: tstack-plan
description: "Break an approved spec into ordered, independently verifiable units with dependencies and stop rules, saved as PLAN.md. Use after tstack-spec or for any multi-step task."
---

# tstack-plan

Borrowed from pstack `principle-sequence-verifiable-units` and `figure-it-out`, and from gstack `autoplan` (review lenses) and `eval-plan` (stop rules set in advance).

## Output
Write `PLAN.md`. Start from `templates/PLAN.md` in the tstack repo ([on GitHub](https://github.com/tanishqnalloju/tstack/blob/main/templates/PLAN.md)). The plan seeds `LEDGER.md` with one row per unit.

## Steps
1. Read SPEC.md. Every acceptance check must map to at least one unit.
2. **Decompose.** Cut the work into units. A good unit meets these tests.
   - It ends in a state you can verify, such as a passing test, command output, or a screenshot.
   - It fits one agent session, roughly under an hour of agent work.
   - It touches a small, named set of files.
   - You can revert it alone.
3. **Order.** Put foundations and risky spikes first. Mark dependencies, for example `U3 needs U1`. Mark units that share no files as `parallel-ok` for tstack-fanout.
4. **Stop rules.** Write them before you start. Say when to halt and re-plan, for example when two units fail verify, a spike disproves an assumption, or the budget runs out.
5. **Review lenses.** Read the plan once from each of three views.
   - Engineering asks whether the plan is buildable and covers the failure modes.
   - Product asks whether the plan delivers the goals.
   - Operations asks whether the result can be deployed and rolled back.
   Fix the gaps, and note the decisions.
6. Write PLAN.md, and create the LEDGER.md rows with status `todo`.

## Rules
- Every unit needs a verify step. If you cannot say how to check a unit, split it or spike it.
- Re-planning is normal. Edit PLAN.md, bump its revision, and log why in LEDGER.md.
- Keep the plan as the single source of truth for scope. Put work that is not in the plan in "Parking lot", and don't do it silently.
