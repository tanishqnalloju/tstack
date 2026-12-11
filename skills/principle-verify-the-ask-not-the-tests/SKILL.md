---
name: principle-verify-the-ask-not-the-tests
description: Apply before writing tests or claiming a task is done. Clarify ambiguous requirements first, validate against the live artifact, and only codify confirmed requirements into regression tests.
---

# Clarify the Ask Before Turning It Into Tests

Do not use unit tests you wrote yourself as proof that a feature satisfies the user's request. When the same agent interprets an ambiguous ask, writes the code, and writes the tests, a green suite only cements the agent's own guesses — not what the user actually wanted.

## 1. Surface ambiguity before codifying it
- Before turning a requirement into code or automated tests, check for ambiguous behavior, unstated defaults, or edge cases.
- If a detail could change the expected outcome, ask the user and confirm it first instead of silently assuming an answer and encoding that assumption in tests.

## 2. Validate against the live artifact
- Verify every confirmed requirement directly on the real, running artifact (live UI, real API, real data, real user flow).
- Report what you actually observed for each requirement — never cite a passing unit-test count as proof that the deliverable works.
- If part of the ask is unmet, assumed, or only partially covered, say so plainly.

## 3. Only turn confirmed requirements into tests
- Automated tests exist to lock down **confirmed requirements** so future versions do not regress — not to self-certify brand-new work or unconfirmed guesses.
- Never pad a deliverable with tests written just to pass the implementation you just wrote.
