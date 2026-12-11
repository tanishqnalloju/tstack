---
name: tstack-motion-audit
description: "Critically review and improve an existing website's motion and UX: inventory every animation, cut what has no purpose, measure perf and reduced-motion behaviour, rank fixes, and stop for approval before shipping. Use for 'audit motion', 'improve animations', 'make the site feel better'."
---

# tstack-motion-audit

Borrowed from Tanishq's original `motion-audit` workflow (precedence rules, motion principles, review gate), the official GSAP skills (`gsap-core`, `gsap-timeline`, `gsap-scrolltrigger`, `gsap-performance`), pstack `how`, `why`, and `interrogate` (through tstack-review), and gstack `qa` and `benchmark` (measure before and after).

## State
`MOTION-AUDIT.md` at the repo root holds the inventory, findings, ranked fixes, before-and-after metrics, and decisions. Screenshots and traces go in `motion-audit/`, under `before/` and `after/`. If the audit is part of a larger plan, add progress rows to LEDGER.md. Resume from these files, not from chat.

## 0. Precedence (resolves conflicts)
1. Accessibility and reduced motion beat everything.
2. Measured performance (CLS, long tasks, dropped frames) beats taste.
3. Restraint sets the budget. One orchestrated moment beats ten scattered effects.
4. Use GSAP or ScrollTrigger only where CSS, the Web Animations API, or IntersectionObserver can't do the job, such as scrub, pin, sequencing, or Flip. Each use needs a stated reason.
5. The duration and easing tokens in section 2 are the default, and GSAP eases map to them.

## 1. Inventory and critical review (read-only)
- Serve the site locally, and respect any base path. Map the pages and every animation, including CSS keyframes and transitions, JS and GSAP tweens, ScrollTriggers, rAF loops, and Lottie or canvas.
- Write the inventory into MOTION-AUDIT.md.
  `| # | Page | Element | Trigger | Properties | Duration/ease | Tool | Purpose | Reduced-motion behaviour | Verdict |`
  The verdict is `keep`, `fix`, or `cut`.
- **Purpose test.** If an animation communicates nothing, such as a state change, hierarchy, feedback, or continuity, mark it `cut`. Mark it `cut` too if it blocks a task or delays input.
- **Slop test.** Flag each of these. Hover lifts scattered on every card. A fade-in on everything as you scroll. Bounce or elastic easing on UI. Glows on dark backgrounds. The same template rhythm on every section. Infinite decorative loops.
- Make no edits in this phase.

## 2. Motion principles (the bar for `keep`)
- Ask whether the element should animate at all. If yes, define the purpose, property, curve and duration, interruption, and exit.
- Animate `transform` and `opacity` only, and never `top`, `left`, `width`, or `height`.
- Use these durations. Micro interactions take 100 to 150ms, short animations take 200 to 300ms, and long animations take 300 to 500ms. Exits take about 75% of the enter time.
- Use ease-out for enter, ease-in for exit, and ease-in-out for toggles. Don't use the browser-default `ease`.
- Use one page-load sequence, with a total stagger of at most about 500ms.
- Hover and press states reverse cleanly when interrupted.
- Infinite motion must be pausable or capped.

## 3. Measure baseline (via tstack-verify)
Use an installed Chrome or Chromium binary in headless mode with DevTools tracing. `npx playwright` is optional if you want scripted runs, and it downloads on first use. Put the script in `scripts/verify-motion` so the after-run is identical.
For each key page, on desktop (1440x900) and on mobile (390x844, 4x-throttled CPU), collect these. Use the capture setting in [ui-gates.md](https://github.com/tanishqnalloju/tstack/blob/main/skills/tstack-verify/references/ui-gates.md), and label every number as a lab measurement.
- CLS, LCP, long tasks over 50ms (count and total ms), and dropped frames during load and during a scripted scroll.
- Screenshots of the initial load and mid-scroll, and the same screenshots with `prefers-reduced-motion: reduce` emulated.
- Save the results to `motion-audit/before/`, and fill the metrics table in section 6. State anything you could not measure.

Also flag layout-property animation, raw `scroll` listeners, heavy `blur` or `backdrop-filter`, and too many simultaneous tweens.

## 4. Ranked fixes
- Rank the findings by impact times effort, and write them into MOTION-AUDIT.md with the top 5 first. For each fix, record the inventory number, the problem, the evidence (a metric or screenshot path), the proposed change, the exact files, and the risk.
- List deletions separately. They need explicit approval.

### Implementation guidance (GSAP when justified)
- In core, use `to`, `from`, and `fromTo`, use `autoAlpha`, and use `x` and `y` instead of `left` and `top`. Use `gsap.matchMedia()` for breakpoints and reduced motion.
- In timelines, use labels and position parameters for the load sequence.
- In ScrollTrigger, use `batch()` for reveals and a small scrub, pin only with a purpose, debounce `refresh()`, and kill triggers on teardown.
- Use the SplitText, Flip, or CustomEase plugins only when justified, and call `registerPlugin` once.
- For performance, set `will-change` only while animating, batch reads before writes, use `quickTo` for pointer-follow, and pause work that is off-screen.

### Reduced motion (tiered)
Remove spatial motion, replace it with opacity crossfades, and keep essential feedback and focus states. Prefer `animation: none; transition: none` over squashing durations. Verify by emulation.

## 5. Approval stop (before any change ships)
Present the inventory summary, the top 5 fixes, the before screenshots, the baseline metrics, the files to change, and the deletions. **Wait for the user's explicit approval.** Don't push or deploy to production without it. Use a staging host first if one exists.

## 6. After approval, implement, re-measure, and review
1. Make small diffs, with one fix per commit.
2. Re-run `scripts/verify-motion` and save the results to `motion-audit/after/`, on the same pages and under the same conditions.
3. Fill the before-and-after table in MOTION-AUDIT.md.
   `| Page | Condition | Metric | Before | After | Delta |`
   Add side-by-side screenshot paths, before and after, for normal and reduced motion.
4. Run tstack-review on the diff with the correctness, accessibility, performance, and simplicity lenses, plus a blast-radius check on shared CSS and JS.
5. Explain every metric that moved, and any that got worse. Ship through tstack-ship.

## Rules
- Every finding needs evidence, such as numbers, a trace, or a screenshot path.
- Never claim a performance win you didn't measure under the same conditions.
