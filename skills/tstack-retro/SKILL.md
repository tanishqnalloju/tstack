---
name: tstack-retro
description: "Extract lessons from a finished run and turn each into an edit to a skill, template, or project doc. Use at the end of a task or after a painful failure."
---

# tstack-retro

Borrowed from: pstack `reflect` (route each learning to a concrete edit), `principle-encode-lessons-in-structure`; gstack `retro` and `learn`.

## Inputs
SPEC.md, PLAN.md (all revisions), LEDGER.md, reviews/, handoffs/.

## Steps
1. **Facts.** Planned vs actual units, re-plans and why, blockers and how long, verify failures, review must-fixes.
2. **Patterns.** What repeated? Where did time go? Which handoffs came back incomplete? Which checks caught real bugs?
3. **Route each lesson to structure.** Every lesson becomes one concrete edit, never just a note:
   - a tstack skill step (edit `skills/<name>/SKILL.md`);
   - a template field (`templates/*.md`);
   - a project check (new test, lint rule, verify script);
   - a project doc (AGENTS.md, README).
4. Make the edits (or draft them if they belong to someone else) and list them.
5. Write `RETRO.md`: 5 to 10 lines of facts, lessons, edits made.

## Rules
- A lesson with no edit attached will be forgotten; either encode it or drop it.
- Blame the process, not the agent. Fix the structure that allowed the mistake.
- Keep it short. A retro nobody reads changed nothing.
