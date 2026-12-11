---
name: tstack-verify
description: "Prove each unit works by running real tests or driving the app, and record the evidence in LEDGER.md. A unit is not done until this passes."
---

# tstack-verify

Borrowed from pstack `principle-prove-it-works`, `create-verification-skill`, `tdd`, and `principle-test-behavior-not-implementation`, and from gstack `qa` and `investigate`.

## Steps
1. Read the unit's done criteria in PLAN.md.
2. **Find or build a way to run it.** Use the project's way to exercise behavior, such as the test suite, a CLI, an HTTP call, or a headless browser. If none exists, write a small `scripts/verify-<area>` script first and keep it in the repo, so later units can reuse it.
3. **Test behavior, not implementation.** Check what a user or caller sees. Prefer one end-to-end check over many mocks.
4. **Run it.** Capture the command and the key lines of output.
5. **Try to break it.** Try one edge case, one bad input, and one regression check on neighboring behavior.
6. **Record.** Set the LEDGER.md unit row to `done` with evidence, such as the command and its result, or the path to a log or screenshot. On failure, set the status to `doing` or `blocked` and add a log row.

## When it fails
Debug the root cause. Reproduce the failure, narrow it down, form a hypothesis, test the hypothesis, fix the cause rather than the symptom, and re-run. Log each hypothesis you tried so the next agent doesn't repeat it.

## Rules
- "It compiles" and "the code looks right" are not verification.
- If a metric changed, explain why.
- Never mark a unit `done` on someone's word alone, including your own earlier claim.
