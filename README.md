# tstack

Short, file-backed [Agent Skills](https://agentskills.io) for steering large, multi-step agent tasks: from a vague request to a verified, shipped change.

Each skill is a plain `skills/<name>/SKILL.md` folder and works on its own.

## Why tstack

Large agent tasks drift. Context fills up and gets compacted or reset, parallel workers return half-checked work, and "done" often means "looks done". tstack keeps the task steerable with two choices:

- **Short skills.** Every `SKILL.md` is under 80 lines, so loading one costs little context. Each has a trigger description, hard rules, and a defined output.
- **State in files, not chat.** Specs, plans, progress, decisions, checkpoints, handoffs, and reviews are written to files in the project. A fresh session, or a different agent, can read them and continue without the chat history. Every unit needs recorded evidence before it counts as done.

There are exactly two points where tstack stops and waits for you: approving the spec, and anything that others can see (push, PR, merge, deploy, send). Reversible work does not wait on you.

## Install

With the [`skills` CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add tanishqnalloju/tstack
```

Pick Claude Code, Codex, or Cursor when prompted, or name them:

```bash
npx skills add tanishqnalloju/tstack -a claude-code codex cursor
```

Useful flags: `-g` installs for your user instead of the current project, `-s <skill>` installs only some skills, `-l` lists the skills without installing. Checked with `skills` CLI 1.5.18: `npx skills add <source> --list` finds all 12 skills in the `skills/` layout.

### Manual install

Copy the skill folders you want into your agent's skills directory:

| Agent | Project | User |
|-------|---------|------|
| Claude Code | `.claude/skills/<name>/` | `~/.claude/skills/<name>/` |
| Codex, Cursor | `.agents/skills/<name>/` | `~/.agents/skills/<name>/` |

```bash
git clone https://github.com/tanishqnalloju/tstack.git
mkdir -p .claude/skills
cp -r tstack/skills/tstack-spec .claude/skills/
```

The [`templates/`](templates/) folder is not copied by the installer. Skills describe their output formats inline, and you can copy the templates into a project if you want a starting point.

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

- **Gate 1, [`tstack-spec`](skills/tstack-spec/SKILL.md):** shows you the spec and waits. Planning never starts on an unapproved spec.
- **Gate 2, [`tstack-ship`](skills/tstack-ship/SKILL.md):** shows branch, diff summary, test results, and PR text, and waits for an explicit yes before pushing, opening a PR, merging, or deploying.

[`tstack-motion-audit`](skills/tstack-motion-audit/SKILL.md) is a domain skill for web motion. It runs its own loop and has its own approval stop before any change ships, then hands off to `tstack-review` and `tstack-ship`.

## Skills

| Skill | Purpose | State file |
|-------|---------|------------|
| [`tstack-spec`](skills/tstack-spec/SKILL.md) | Turn a vague request into an approved spec with goals, non-goals, and acceptance checks, after reading the code. **Approval gate.** | `SPEC.md` |
| [`tstack-plan`](skills/tstack-plan/SKILL.md) | Break the spec into ordered, verifiable units with dependencies and stop rules. | [`PLAN.md`](templates/PLAN.md), seeds `LEDGER.md` |
| [`tstack-architect`](skills/tstack-architect/SKILL.md) | Sketch interfaces, types, and modules before implementation; flag lock-in decisions. | `ARCHITECTURE.md` (or `.tstack/ARCH.md`), stub files |
| [`tstack-ledger`](skills/tstack-ledger/SKILL.md) | Keep a running progress and decision log, updated after every unit. | [`LEDGER.md`](templates/LEDGER.md) |
| [`tstack-checkpoint`](skills/tstack-checkpoint/SKILL.md) | Save and resume working state so a fresh agent can continue with no chat history. | `CHECKPOINT.md` |
| [`tstack-fanout`](skills/tstack-fanout/SKILL.md) | Send independent units to parallel subagents (swarm or arena) and collect results with evidence. | Per-worker briefs, `LEDGER.md` |
| [`tstack-handoff`](skills/tstack-handoff/SKILL.md) | Write a standard brief for passing work between agents or people, and check what comes back. | [`handoffs/<date>-<slug>.md`](templates/HANDOFF.md) |
| [`tstack-verify`](skills/tstack-verify/SKILL.md) | Prove each unit works by running real checks; record the evidence in the ledger. | `LEDGER.md`, optional `scripts/verify-<area>` |
| [`tstack-review`](skills/tstack-review/SKILL.md) | Adversarial review through several lenses plus a blast-radius check before landing. | `reviews/<date>-<slug>.md` |
| [`tstack-ship`](skills/tstack-ship/SKILL.md) | Gated landing: sync, test, changelog, PR. **Approval gate** before anything others can see. | `CHANGELOG`, `LEDGER.md` |
| [`tstack-retro`](skills/tstack-retro/SKILL.md) | Turn lessons from a finished run into edits to skills, templates, or project checks. | `RETRO.md` |
| [`tstack-motion-audit`](skills/tstack-motion-audit/SKILL.md) | Audit and improve a site's motion: inventory, measured before/after performance and screenshots, ranked fixes, approval stop. | `MOTION-AUDIT.md`, `motion-audit/` |

## File-based state and templates

State files live in the project being worked on, not in this repo. The templates give three of them a fixed shape:

- [`templates/PLAN.md`](templates/PLAN.md): unit table (files, dependencies, parallel-ok, verify criteria), acceptance-check-to-unit map, stop rules, review lenses, parking lot, revision history.
- [`templates/LEDGER.md`](templates/LEDGER.md): a units table (status: `todo`, `doing`, `blocked`, `verify`, `done`, `dropped`) and an append-only log (type: `decision`, `progress`, `blocker`, `replan`, `finding`).
- [`templates/HANDOFF.md`](templates/HANDOFF.md): goal, context links, allowed and forbidden files, done criteria, return format, and limits.

Other state files the skills write: `SPEC.md`, `ARCHITECTURE.md`, `CHECKPOINT.md`, `reviews/`, `RETRO.md`, and `MOTION-AUDIT.md`.

## Design rules

1. **State lives in files, not chat.**
2. **Short skills.** Each `SKILL.md` stays under about 150 lines to protect the context window; the current longest is under 80.
3. **Every unit ends in a verifiable state,** and "done" requires evidence: a command and its output, a test name, a file path, or a commit.
4. **Two approval points only:** the spec, and anything externally visible. Don't block on the human for reversible work.
5. **Summaries in the main thread, bulk in subagents.**
6. **Lessons become structure.** A retro finding is an edit to a skill, template, or check, not a note.

## Credits and inspiration

tstack borrows ideas from these projects, all read from source. All skill text in this repo is original; no text is copied.

- [garrytan/gstack](https://github.com/garrytan/gstack): role-based skills such as `spec`, `autoplan` / `plan-eng-review`, `eval-plan`, `context-save` / `context-restore`, `review`, `cso`, `qa`, `investigate`, `ship`, `land-and-deploy`, `canary`, `guard` / `careful`, `retro`, `learn`, and `pair-agent`.
- [backnotprop/pstack](https://github.com/backnotprop/pstack) (mirror of Cursor's `cursor/plugins/pstack`): `figure-it-out`, `architect`, `show-me-your-work`, `swarm`, `arena`, `interrogate`, `blast-radius`, `recall`, `ketchup`, `reflect`, `tdd`, `create-verification-skill`, and principles such as `sequence-verifiable-units`, `guard-the-context-window`, `prove-it-works`, `never-block-on-the-human`, and `encode-lessons-in-structure`.
- The official GSAP skills (`gsap-core`, `gsap-timeline`, `gsap-scrolltrigger`, `gsap-performance`), whose guidance informs `tstack-motion-audit`. That skill is reworked from the author's own `motion-audit` workflow.

## License

[MIT](LICENSE) © 2026 Tanishq Nalloju
