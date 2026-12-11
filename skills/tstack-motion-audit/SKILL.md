---
name: tstack-motion-audit
description: "Critically review and improve an existing website's motion and UX: inventory every animation, cut what has no purpose, measure perf and reduced-motion behaviour, rank fixes, and stop for approval before shipping. Use for 'audit motion', 'improve animations', 'make the site feel better'."
---

# tstack-motion-audit

Borrowed from: Tanishq's original `motion-audit` workflow (precedence rules, motion principles, review gate), official GSAP skills (`gsap-core`, `gsap-timeline`, `gsap-scrolltrigger`, `gsap-performance`), pstack `how`/`why` and `interrogate` (via tstack-review), gstack `qa`/`benchmark` (measure before and after).

## State
`MOTION-AUDIT.md` at the repo root holds everything: inventory, findings, ranked fixes, before/after metrics, decisions. Screenshots and traces go in `motion-audit/` (`before/`, `after/`). Progress rows go in LEDGER.md if the audit is part of a larger plan. Resume from these files, not chat.

## 0. Precedence (resolves conflicts)
1. Accessibility and reduced motion beat everything.
2. Measured perf (CLS, long tasks, dropped frames) beats taste.
3. Restraint sets the budget: one orchestrated moment beats ten scattered effects.
4. GSAP/ScrollTrigger only where CSS or IntersectionObserver can't do it (scrub, pin, sequencing, Flip). Each use needs a stated reason.
5. The duration/easing tokens in section 2 are the default; GSAP eases map to them.

## 1. Inventory and critical review (read-only)
- Serve the site locally (respect any base path). Map pages and every animation: CSS keyframes/transitions, JS/GSAP tweens, ScrollTriggers, rAF loops, Lottie/canvas.
- Write the inventory into MOTION-AUDIT.md:
  `| # | Page | Element | Trigger | Properties | Duration/ease | Tool | Purpose | Reduced-motion behaviour | Verdict |`
  Verdict is `keep`, `fix`, or `cut`.
- **Purpose test:** if it communicates nothing (state change, hierarchy, feedback, continuity), mark `cut`.
- **Slop test** (flag each): hover lifts scattered on every card; fade-in on everything as you scroll; bounce/elastic easing on UI; glows on dark backgrounds; identical template rhythm on every section; infinite decorative loops.
- No edits in this phase.

## 2. Motion principles (the bar for `keep`)
- Should it animate at all? If yes, define purpose, property, curve and duration, interruption, exit.
- Animate `transform` and `opacity` only; never `top/left/width/height`.
- Durations: micro 100 to 150ms, short 200 to 300ms, long 300 to 500ms. Exits about 75% of enter.
- Easing: ease-out for enter, ease-in for exit, ease-in-out for toggles. No browser-default `ease`.
- One page-load sequence; total stagger at most ~500ms.
- Hover/press states reverse cleanly when interrupted.
- Infinite motion must be pausable or capped.

## 3. Measure baseline (via tstack-verify)
Use an installed Chrome or Chromium binary headless with DevTools tracing; `npx playwright` is optional if you want scripted runs (it downloads on first use). Put the script in `scripts/verify-motion` so the after-run is identical.
For each key page, on desktop and on 4x-throttled mobile CPU:
- CLS, LCP, long tasks over 50ms (count and total ms), dropped frames during load and a scripted scroll.
- Screenshots: initial load, mid-scroll, and the same with `prefers-reduced-motion: reduce` emulated.
- Save to `motion-audit/before/` and fill the metrics table (section 6). State anything you could not measure.

Also flag: layout-property animation, raw `scroll` listeners, heavy `blur`/`backdrop-filter`, too many simultaneous tweens.

## 4. Ranked fixes
- Rank findings by impact × effort into MOTION-AUDIT.md; top 5 first. Each fix: inventory #, problem, evidence (metric or screenshot path), proposed change, exact files, risk.
- Deletions are listed separately and need explicit approval.

### Implementation guidance (GSAP when justified)
- core: `to/from/fromTo`, `autoAlpha`, `x/y` not `left/top`, `gsap.matchMedia()` for breakpoints and reduced motion.
- timeline: labels and position params for the load sequence.
- ScrollTrigger: `batch()` for reveals, small scrub, pin only with purpose, debounced `refresh()`, kill on teardown.
- plugins: SplitText/Flip/CustomEase only when justified; `registerPlugin` once.
- perf: `will-change` only while animating, batch reads before writes, `quickTo` for pointer-follow, pause off-screen work.

### Reduced motion (tiered)
Remove spatial motion; replace with opacity crossfades; keep essential feedback and focus states. Prefer `animation: none; transition: none` over squashing durations. Verify by emulation.

## 5. Approval stop (before any change ships)
Present: inventory summary, top-5 fixes, before screenshots, baseline metrics, files to change, deletions. **Wait for the user's explicit approval.** No push or production deploy without it; use a staging host first if one exists.

## 6. After approval: implement, re-measure, review
1. Small diffs, one fix per commit.
2. Re-run `scripts/verify-motion` and save the results to `motion-audit/after/`, on the same pages and under the same conditions.
3. Fill the before/after table in MOTION-AUDIT.md:
   `| Page | Condition | Metric | Before | After | Delta |`
   plus side-by-side screenshot paths (before/after, normal and reduced-motion).
4. Run tstack-review on the diff (correctness, a11y, perf, simplicity lenses, plus blast radius on shared CSS/JS).
5. Explain every metric that moved, and any that got worse. Ship via tstack-ship.

## Rules
- Every finding needs evidence (numbers, trace, or screenshot path).
- Never claim a perf win you didn't measure under the same conditions.
