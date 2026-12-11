---
name: tstack-spec
description: "Turn a vague request into an approved spec with goals, non-goals, and acceptance checks, after reading the code. Use for /spec or any large task that starts fuzzy."
---

# tstack-spec

Borrowed from gstack `spec` (five phases, mandatory code reading, outside review gate) and from pstack `principle-attack-the-premise`.

## Output
Write `SPEC.md` at the repo root (or `.tstack/SPEC.md`). Write one spec per task.

## Steps
1. **Why.** Write the problem in two sentences. Say who has the problem and what changes when it is solved. If you cannot, ask one question, not five.
2. **Attack the premise.** Ask whether this is the right problem. Name one cheaper alternative and why it loses or wins.
3. **Read the code.** Before you write the scope, open the files the change touches. List them with paths. Don't write a spec from imagination.
4. **Scope.** List the goals as bullets, the non-goals as explicit bullets, and the constraints, such as performance, compatibility, security, and budget.
5. **Acceptance checks.** Give each goal at least one check that a machine or a person can run, such as a command, a test name, or a URL with the expected result. "Works well" is not a check. For a UI goal, name the route, viewport, state, and input method (mouse, touch, or keyboard), and pick the matching gate from [ui-gates.md](https://github.com/tanishqnalloju/tstack/blob/main/skills/tstack-verify/references/ui-gates.md).
6. **Risks and unknowns.** Ask what could make the plan wrong. Give each unknown a spike or a question.
7. **Self-review.** Score the spec from 1 to 10 on four points, which are clear, scoped, checkable, and grounded in code. If the score is below 7, fix the spec before you show it to anyone. If a second model or reviewer is available, ask it to score the spec too.
8. **Approval point.** Show the spec to the user, and wait for approval before planning starts. This is the first approval gate. The second is tstack-ship, before anything others can see. Record the approval, with who approved and when, at the bottom of SPEC.md.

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
- Keep specs short. If a spec runs over two screens, split the task into several specs.
- Never start tstack-plan on an unapproved spec.
