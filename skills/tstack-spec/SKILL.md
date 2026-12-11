---
name: tstack-spec
description: "Turn a vague request into an approved spec with goals, non-goals, and acceptance checks, after reading the code. Use for /spec or any large task that starts fuzzy."
---

# tstack-spec

Borrowed from: gstack `spec` (five phases, mandatory code reading, outside review gate), pstack `principle-attack-the-premise`.

## Output
`SPEC.md` at the repo root (or `.tstack/SPEC.md`). One spec per task.

## Steps
1. **Why.** Write the problem in two sentences: who hurts, what changes when it is solved. If you cannot, ask one question, not five.
2. **Attack the premise.** Is this the right problem? Name one cheaper alternative and why it loses (or wins).
3. **Read the code.** Before writing scope, open the files the change touches. List them with paths. No spec is written from imagination.
4. **Scope.** Goals (bullets), non-goals (bullets, explicit), constraints (perf, compat, security, budget).
5. **Acceptance checks.** Each goal gets at least one check a machine or a person can run: a command, a test name, a URL plus expected result. "Works well" is not a check.
6. **Risks and unknowns.** What could make the plan wrong. Each unknown gets a spike or a question.
7. **Self-review.** Score the spec from 1 to 10 on: clear, scoped, checkable, grounded in code. Below 7, fix it before showing anyone. If a second model or reviewer is available, ask it to score too.
8. **Approval point.** Show the spec to the user and wait for approval before planning starts. This is the first approval gate. The second is tstack-ship, before anything others can see. Record approval (who, when) at the bottom of SPEC.md.

## SPEC.md shape
```
# Spec: <title>
## Why
## Alternatives considered
## Files read
## Goals / Non-goals / Constraints
## Acceptance checks
| # | Goal | Check (command or observation) | Expected |
## Risks and unknowns
## Score: n/10 (reason)
## Approved: <who> <date>
```

## Rules
- Specs are short. Over two screens means the task should be split into several specs.
- Never start tstack-plan on an unapproved spec.
