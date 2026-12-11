---
name: tstack-ship
description: "Gated landing: sync with base, run tests, update changelog, open a PR. Stops for the user's approval before anything visible to others (push, merge, deploy, messages)."
---

# tstack-ship

Borrowed from gstack `ship`, `land-and-deploy`, `canary`, `guard`, and `careful`, and from pstack `principle-make-operations-idempotent`.

## Preconditions
- All PLAN.md units are `done` or `dropped` in LEDGER.md, with evidence.
- The latest tstack-review verdict is `ready` or `ready with notes`.

## Steps
1. Sync. Fetch, then merge or rebase on the base branch. Resolve conflicts, and re-run the checks.
2. Run the full test suite and any `scripts/verify-*`. Record the results.
3. Update CHANGELOG, and VERSION if the project uses one. Write the PR description from the SPEC.md goals and the LEDGER.md evidence.
4. **Approval point.** Show the user the branch, the diff summary, the test results, and the PR text. Wait for an explicit yes before pushing, opening the PR, merging, or deploying.
5. After approval, push and open the PR. Merge or deploy only if the user approves that separately.
6. After deploy, run a canary check, such as a smoke test, error rates, or a key page. Record it. If it fails, roll back first and investigate second.
7. Add a final LEDGER.md row that says what shipped, where, and a link.

## Rules
- Every step must be safe to re-run.
- Don't force-push, rewrite history, or skip hooks without the user's explicit say-so.
- Warn before destructive commands, and keep edits inside the repo.
