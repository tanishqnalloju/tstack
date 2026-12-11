# tstack

Short, file-backed [Agent Skills](https://agentskills.io) for steering a large, multi-step agent task. They cover the work that starts with a vague request and ends with a verified, shipped change.

Each skill is a folder, `skills/<name>/`, that holds one `SKILL.md`. Each skill also works on its own.

## Why tstack

Large agent tasks drift. The context fills up and gets compacted or reset, parallel workers return half-checked work, and "done" often means "looks done". tstack keeps the task steerable in two ways.

- **Short skills.** Every `SKILL.md` stays under 150 lines, and the longest is under 80, so loading one uses little context. Each has a trigger description, hard rules, and a defined output.
- **State in files, not chat.** The agent writes specs, plans, progress, decisions, checkpoints, handoffs, and reviews to files in the project. A fresh session, or a different agent, can read those files and continue without the chat history. A unit counts as done only when it has recorded evidence.

In the main workflow, tstack stops and waits for you at two points. The first is when you approve the spec. The second is before anything that others can see, such as a push, PR, merge, deploy, or sent message. Reversible work does not wait for you. [`tstack-motion-audit`](skills/tstack-motion-audit/SKILL.md) adds its own approval stop before it changes a site.

## Install

Install with the [`skills` CLI](https://github.com/vercel-labs/skills).

```bash
npx skills add tanishqnalloju/tstack
```

When prompted, pick Claude Code, Codex, or Cursor. You can also name the agents on the command line.

```bash
npx skills add tanishqnalloju/tstack -a claude-code codex cursor
```

You can add these flags.

- `-g` installs the skills for your user instead of the current project.
- `-s <skill>` installs only the skills you name.
- `-l` lists the skills in the repo without installing them.

### Install manually

Copy the skill folders you want into your agent's skills directory.

| Agent | Project | User |
|-------|---------|------|
| Claude Code | `.claude/skills/<name>/` | `~/.claude/skills/<name>/` |
| Codex and Cursor | `.agents/skills/<name>/` | `~/.agents/skills/<name>/` |

This example installs `tstack-spec` for Claude Code in the current project.

```bash
git clone https://github.com/tanishqnalloju/tstack.git
mkdir -p .claude/skills
cp -r tstack/skills/tstack-spec .claude/skills/
```

The installer copies each skill folder only, so it does not copy the [`templates/`](templates/) folder. When a skill names a template and you don't have the tstack repo checked out, open the template on GitHub or write the file from the format in the skill.

## Workflow

```
tstack-spec  ──[ you approve the spec ]──▶  tstack-plan  ──▶  (tstack-architect)
                                                               │
                                                               ▼
                  ┌──────── build each plan unit ────────┐
                  │  tstack-ledger   log status + decisions
                  │  tstack-verify   prove it, record evidence
                  │  tstack-fanout   parallel workers (optional)
                  │  tstack-handoff  briefs between agents (optional)
                  │  tstack-checkpoint  save/resume across sessions
                  └──────────────────┬───────────────────┘
                                     ▼
                              tstack-review  ──▶  tstack-ship  ──[ you approve ]──▶  push / PR
                                     │
                                     ▼
                               tstack-retro
```

- **Gate 1, [`tstack-spec`](skills/tstack-spec/SKILL.md).** The skill shows you the spec and waits. Planning never starts on a spec you haven't approved.
- **Gate 2, [`tstack-ship`](skills/tstack-ship/SKILL.md).** The skill shows the branch, the diff summary, the test results, and the PR text. It waits for your explicit yes before it pushes, opens a PR, merges, or deploys.

[`tstack-motion-audit`](skills/tstack-motion-audit/SKILL.md) is a domain skill for web motion. It follows its own steps and stops for your approval before it changes the site. Then it hands off to `tstack-review` and `tstack-ship`.

## Skills

| Skill | Purpose | State file |
|-------|---------|------------|
| [`tstack-spec`](skills/tstack-spec/SKILL.md) | Turn a vague request into an approved spec with goals, non-goals, and acceptance checks, after reading the code. Approval gate. | `SPEC.md` |
| [`tstack-plan`](skills/tstack-plan/SKILL.md) | Break the spec into ordered, verifiable units with dependencies and stop rules. | [`PLAN.md`](templates/PLAN.md), and it seeds `LEDGER.md` |
| [`tstack-architect`](skills/tstack-architect/SKILL.md) | Sketch interfaces, types, and modules before implementation, and flag decisions that are expensive to reverse, such as choosing a design system. | `ARCHITECTURE.md` (or `.tstack/ARCH.md`), stub files |
| [`tstack-ledger`](skills/tstack-ledger/SKILL.md) | Keep a running progress and decision log, updated after every unit. | [`LEDGER.md`](templates/LEDGER.md) |
| [`tstack-checkpoint`](skills/tstack-checkpoint/SKILL.md) | Save and resume working state so a fresh agent can continue with no chat history. | `CHECKPOINT.md` |
| [`tstack-fanout`](skills/tstack-fanout/SKILL.md) | Send independent units to parallel subagents, either different units (swarm) or competing attempts (arena), and collect results with evidence. | One brief per worker, `LEDGER.md` |
| [`tstack-handoff`](skills/tstack-handoff/SKILL.md) | Write a standard brief for passing work between agents or people, and check what comes back. | [`handoffs/<date>-<slug>.md`](templates/HANDOFF.md) |
| [`tstack-verify`](skills/tstack-verify/SKILL.md) | Prove each unit works by running real checks, and record the evidence in the ledger. UI units also get the capture, keyboard, accessibility, and per-area checks in [`references/ui-gates.md`](skills/tstack-verify/references/ui-gates.md). | `LEDGER.md`, optional `scripts/verify-<area>` |
| [`principle-verify-the-ask-not-the-tests`](skills/principle-verify-the-ask-not-the-tests/SKILL.md) | Clarify ambiguous requirements before writing tests, check each confirmed requirement on the live artifact, and turn only confirmed requirements into regression tests. | None |
| [`tstack-review`](skills/tstack-review/SKILL.md) | Review the change adversarially through several lenses, including accessibility and UX for UI diffs, and check its blast radius before it lands. | `reviews/<date>-<slug>.md` |
| [`tstack-ship`](skills/tstack-ship/SKILL.md) | Land the change in steps. Sync, test, update the changelog, and open a PR. Approval gate before anything others can see. | `CHANGELOG`, `LEDGER.md` |
| [`tstack-retro`](skills/tstack-retro/SKILL.md) | Turn lessons from a finished run into edits to skills, templates, or project checks. | `RETRO.md` |
| [`tstack-motion-audit`](skills/tstack-motion-audit/SKILL.md) | Audit and improve a site's motion with an inventory, measured before-and-after performance, screenshots, and ranked fixes. Stops for approval. | `MOTION-AUDIT.md`, `motion-audit/` |

## File-based state and templates

State files live in the project you work on, not in this repo. The templates give three of them a fixed shape.

- [`templates/PLAN.md`](templates/PLAN.md) holds the unit table (files, dependencies, parallel-ok, verify criteria), the map from acceptance checks to units, the stop rules, the review lenses, the parking lot, and the revision history.
- [`templates/LEDGER.md`](templates/LEDGER.md) holds a units table and an append-only log. A unit's status is one of `todo`, `doing`, `blocked`, `verify`, `done`, or `dropped`. A log row's type is one of `decision`, `progress`, `blocker`, `replan`, or `finding`.
- [`templates/HANDOFF.md`](templates/HANDOFF.md) holds the goal, links to context, the files the receiver may and may not change, the done criteria, the return format, and the limits.

A skill can keep longer reference material in `skills/<name>/references/`. The installer copies it with the skill. `tstack-verify` has [`references/ui-gates.md`](skills/tstack-verify/references/ui-gates.md).

The skills also write `SPEC.md`, `ARCHITECTURE.md`, `CHECKPOINT.md`, `reviews/`, `RETRO.md`, and `MOTION-AUDIT.md`.

## Design rules

1. **State lives in files, not chat.**
2. **Short skills.** Each `SKILL.md` stays under about 150 lines to protect the context window. The longest one now is under 80.
3. **Every unit ends in a verifiable state.** "Done" requires evidence, such as a command and its output, a test name, a file path, or a commit.
4. **Two approval points in the main workflow.** You approve the spec, and you approve anything others can see. Don't block on the human for reversible work. A domain skill can add its own approval stop, as `tstack-motion-audit` does.
5. **Summaries in the main thread, bulk in subagents.**
6. **Lessons become structure.** A retro finding becomes an edit to a skill, template, or check, not a note.

## Credits and inspiration

tstack borrows ideas from these projects, and the author read each one from source. All skill text in this repo is original, and none is copied.

- [garrytan/gstack](https://github.com/garrytan/gstack) has role-based skills such as `spec`, `autoplan`, `plan-eng-review`, `eval-plan`, `context-save`, `context-restore`, `review`, `cso`, `qa`, `investigate`, `ship`, `land-and-deploy`, `canary`, `guard`, `careful`, `retro`, `learn`, and `pair-agent`.
- [backnotprop/pstack](https://github.com/backnotprop/pstack), a mirror of Cursor's `cursor/plugins/pstack`, has `figure-it-out`, `architect`, `show-me-your-work`, `swarm`, `arena`, `interrogate`, `blast-radius`, `recall`, `ketchup`, `reflect`, `tdd`, and `create-verification-skill`. It also has principles such as `sequence-verifiable-units`, `guard-the-context-window`, `prove-it-works`, `never-block-on-the-human`, and `encode-lessons-in-structure`.
- The official GSAP skills (`gsap-core`, `gsap-timeline`, `gsap-scrolltrigger`, and `gsap-performance`) inform `tstack-motion-audit`. That skill is reworked from Tanishq Nalloju's own `motion-audit` workflow.

## License

[MIT](LICENSE), copyright 2026 Tanishq Nalloju
