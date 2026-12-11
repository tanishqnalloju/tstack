---
name: tstack-verify
description: "Prove each unit works by running real tests or driving the app, and record the evidence in LEDGER.md. A unit is not done until this passes."
---

# tstack-verify

Borrowed from: pstack `principle-prove-it-works`, `create-verification-skill`, `tdd`, `principle-test-behavior-not-implementation`; gstack `qa` and `investigate`.

## Steps
1. Read the unit's done criteria in PLAN.md.
2. **Find or build the lever.** Use the project's way to exercise behavior: test suite, CLI, HTTP call, headless browser. If none exists, write a small `scripts/verify-<area>` script first and keep it in the repo (reused by later units).
3. **Test behavior, not implementation.** Check what a user or caller sees. Prefer one end-to-end check over many mocks.
4. **Run it.** Capture the command and the key lines of output.
5. **Try to break it.** One edge case, one bad input, one regression check on neighboring behavior.
6. **Record.** Set the LEDGER.md unit row to `done` with evidence (command + result, or file path to a log or screenshot). On failure, set the status to `doing` or `blocked` and add a log row.

## When it fails
Use root-cause debugging: reproduce, narrow, hypothesize, test the hypothesis, fix the cause (not the symptom), re-run. Log each hypothesis tried so the next agent doesn't repeat it.

## Rules
- "It compiles" and "the code looks right" are not verification.
- Numbers need explanation: if a metric changed, say why.
- Never mark `done` on someone's word alone, including your own earlier claim.
