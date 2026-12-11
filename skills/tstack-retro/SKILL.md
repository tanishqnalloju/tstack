---
name: tstack-retro
description: "Extract lessons from a finished run and turn each into an edit to a skill, template, or project doc. Use at the end of a task or after a painful failure."
---

# tstack-retro

Borrowed from pstack `reflect` (route each learning to a concrete edit) and `principle-encode-lessons-in-structure`, and from gstack `retro` and `learn`.

## Inputs
SPEC.md, PLAN.md (all revisions), LEDGER.md, reviews/, and handoffs/.

## Steps
1. **Facts.** Compare planned and actual units. Note re-plans and why they happened, blockers and how long they lasted, verify failures, and review must-fixes.
2. **Patterns.** Ask what repeated, where the time went, which handoffs came back incomplete, and which checks caught real bugs.
3. **Route each lesson to structure.** Every lesson becomes one concrete edit, never only a note. The edit goes to one of these places.
   - A tstack skill step (edit `skills/<name>/SKILL.md`).
   - A template field (`templates/*.md`).
   - A project check, such as a new test, lint rule, or verify script.
   - A project doc, such as AGENTS.md or the README.
4. Make the edits, or draft them if they belong to someone else, and list them.
5. Write `RETRO.md` in 5 to 10 lines that cover the facts, the lessons, and the edits made.

## Rules
- A lesson with no edit attached will be forgotten. Either encode it or drop it.
- Blame the process, not the agent. Fix the structure that allowed the mistake.
- Keep it short. A retro nobody reads changed nothing.
