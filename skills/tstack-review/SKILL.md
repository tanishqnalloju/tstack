---
name: tstack-review
description: "Adversarial review from several angles plus a blast-radius check before anything lands. Use before tstack-ship or on any diff you don't fully trust."
---

# tstack-review

Borrowed from pstack `interrogate` (independent reviewers), `blast-radius` (prove safety by running code), and `reflect`, and from gstack `review` (pre-landing review) and `cso` (security lens).

## Steps
1. **Collect the change.** Diff it against the base, SPEC.md, and the LEDGER.md units it claims to finish.
2. **Independent lenses.** Review once per lens, ideally as separate subagents or models that don't see each other's notes. Use these lenses.
   - Correctness covers logic, edge cases, and error handling.
   - Spec fit checks that every acceptance check is met and nothing out of scope was added.
   - Security covers input handling, secrets, authz, and injection.
   - Simplicity looks for dead code, needless abstraction, and unclear names.
   - Accessibility and UX applies when the diff changes UI. Run the keyboard and axe checks and the gate for the area from [ui-gates.md](https://github.com/tanishqnalloju/tstack/blob/main/skills/tstack-verify/references/ui-gates.md).
3. **Blast radius.** Find callers and consumers beyond the diff by searching for symbols, config keys, and schemas. Pick the one fact that makes the change safe, and prove it by running something.
   For a dependency upgrade, read the release notes and migration guide, and diff any copied source, such as files a generator wrote into the repo. A release does not prove the site deployed it. A note that says "no customer-visible changes" needs no visual finding. Record a version only when an artifact states it, and otherwise write "unknown".
4. **Triage findings.** Mark each finding `must-fix`, `should-fix`, or `note`, with a file and line and a suggested fix.
5. **Fix and re-verify** the must-fix items. Log findings and decisions in LEDGER.md.

## Output
Write `reviews/<date>-<slug>.md`. It holds the findings table, the blast-radius evidence, and a verdict of `ready`, `ready with notes`, or `not ready`.

## Rules
- A reviewer that only praises didn't look. Each lens names at least one risk, or says what it checked.
- Don't review your own work right after you wrote it. Use a fresh context.
