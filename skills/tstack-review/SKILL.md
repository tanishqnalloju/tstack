---
name: tstack-review
description: "Adversarial review from several angles plus a blast-radius check before anything lands. Use before tstack-ship or on any diff you don't fully trust."
---

# tstack-review

Borrowed from: pstack `interrogate` (independent reviewers), `blast-radius` (prove safety by running code), `reflect`; gstack `review` (pre-landing review) and `cso` (security lens).

## Steps
1. **Collect the change.** Diff against base, SPEC.md, and the LEDGER.md units it claims to finish.
2. **Independent lenses.** Review once per lens, ideally as separate subagents or models that don't see each other's notes:
   - correctness: logic, edge cases, error handling;
   - spec fit: every acceptance check met, nothing out of scope added;
   - security: input handling, secrets, authz, injection;
   - simplicity: dead code, needless abstraction, unclear names.
3. **Blast radius.** Find callers and consumers beyond the diff (search for symbols, config keys, schemas). Pick the one fact the change is safe because of, and prove it by running something.
4. **Triage findings.** Each one is `must-fix`, `should-fix`, or `note`, with file:line and a suggested fix.
5. **Fix and re-verify** must-fix items. Log findings and decisions in LEDGER.md.

## Output
`reviews/<date>-<slug>.md`: findings table, blast-radius evidence, verdict (`ready`, `ready with notes`, `not ready`).

## Rules
- A reviewer that only praises didn't look. Each lens names at least one risk, or says what it checked.
- Don't review your own work in the same breath you wrote it; use a fresh context.
