# tstack

Skills for steering large, multi-step agent tasks: from a fuzzy request to a verified, shipped change, with state kept in files so any agent or session can pick up the work.

Plain [Agent Skills](https://agentskills.io): each skill is `skills/<name>/SKILL.md`.

## Flow
spec → plan → (architect) → build units with ledger + verify → fanout / handoff as needed → checkpoint when context fills → review → ship → retro

## Skills
- **tstack-spec**: turn a vague request into an approved spec with goals, non-goals, and acceptance checks, after reading the code.
- **tstack-plan**: break the spec into ordered, verifiable units with dependencies and stop rules (`PLAN.md`).
- **tstack-architect**: sketch interfaces, types, and modules before implementation and flag lock-in decisions.
- **tstack-ledger**: keep a running progress and decision log (`LEDGER.md`), updated after every unit.
- **tstack-checkpoint**: save and resume working state (`CHECKPOINT.md`) so a fresh agent can continue with no chat history.
- **tstack-fanout**: send independent units to parallel subagents (swarm or arena) and collect results plus evidence.
- **tstack-handoff**: standard brief for passing work between agents or people, and check what comes back (`handoffs/`).
- **tstack-verify**: prove each unit works by running real checks; record evidence in the ledger.
- **tstack-review**: adversarial multi-lens review plus a blast-radius check before landing (`reviews/`).
- **tstack-ship**: gated landing (sync, test, changelog, PR) that stops for approval before anything others can see.
- **tstack-motion-audit**: audit and improve a site's motion with an inventory, measured before/after perf and screenshots, and an approval stop (`MOTION-AUDIT.md`).
- **tstack-retro**: turn lessons from a run into edits to skills, templates, or project checks (`RETRO.md`).

## Design rules
1. **State lives in files**, not chat: SPEC.md, PLAN.md, LEDGER.md, CHECKPOINT.md, handoffs/, reviews/, RETRO.md.
2. **Short skills.** Each SKILL.md stays under ~150 lines to protect the context window.
3. **Every unit ends in a verifiable state**, and "done" requires evidence.
4. **Two approval points only:** the spec, and anything externally visible (push, merge, deploy, send). Don't block on the human for reversible work.
5. **Summaries in the main thread, bulk in subagents.**
6. **Lessons become structure:** a retro finding is an edit, not a note.

## Templates
`templates/PLAN.md`, `templates/LEDGER.md`, `templates/HANDOFF.md`.

## Credits
`tstack-motion-audit` is reworked from Tanishq's own `motion-audit` workflow and uses the official GSAP skills.

tstack borrows ideas from two skill collections, read from source:
- [garrytan/gstack](https://github.com/garrytan/gstack): `spec` (phased spec with code reading and review gate), `autoplan` / `plan-eng-review` (review lenses), `eval-plan` (stop rules set in advance), `context-save` / `context-restore`, `review`, `cso`, `qa`, `investigate`, `ship`, `land-and-deploy`, `canary`, `guard` / `careful`, `retro`, `learn`, `pair-agent`.
- [backnotprop/pstack](https://github.com/backnotprop/pstack) (mirror of Cursor's `cursor/plugins/pstack`): `figure-it-out`, `architect`, `show-me-your-work`, `swarm`, `arena`, `interrogate`, `blast-radius`, `recall`, `ketchup`, `reflect`, `tdd`, `create-verification-skill`, and principles such as `sequence-verifiable-units`, `guard-the-context-window`, `prove-it-works`, `never-block-on-the-human`, `encode-lessons-in-structure`.

No code is copied; the skills are rewritten.
