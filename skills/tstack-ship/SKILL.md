---
name: tstack-ship
description: "Gated landing: sync with base, run tests, update changelog, open a PR. Stops for the user's approval before anything visible to others (push, merge, deploy, messages)."
---

# tstack-ship

Borrowed from: gstack `ship`, `land-and-deploy`, `canary`, `guard`/`careful`; pstack `principle-make-operations-idempotent`.

## Preconditions
- All PLAN.md units `done` or `dropped` in LEDGER.md, with evidence.
- Latest tstack-review verdict is `ready` or `ready with notes`.

## Steps
1. Sync: fetch and merge or rebase on the base branch. Resolve conflicts, re-run checks.
2. Run the full test suite and any `scripts/verify-*`. Record results.
3. Update CHANGELOG (and VERSION if the project uses one). Write the PR description from SPEC.md goals and LEDGER.md evidence.
4. **Approval point.** Show the user: branch, diff summary, test results, PR text. Wait for an explicit yes before pushing, opening the PR, merging, or deploying.
5. After approval: push, open the PR. Merge or deploy only if separately approved.
6. After deploy: run a canary check (smoke test, error rates, key page). Record it. If it fails, roll back first, investigate second.
7. Final LEDGER.md row: what shipped, where, link.

## Rules
- Every step must be safe to re-run.
- No force-push, history rewrite, or skipping hooks without the user's explicit say-so.
- Warn before destructive commands; keep edits inside the repo.
