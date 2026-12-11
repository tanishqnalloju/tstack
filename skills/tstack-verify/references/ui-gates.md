# UI gates

Checks for any unit that changes what a user sees. Used by tstack-verify, and read by tstack-spec and tstack-review.

## Capture setting
Fix these for every screenshot, and record them next to the artifact.
- Route, state, theme, locale, login state, consent, time zone, and browser version.
- Viewports are 1440x900 for desktop and 390x844 for mobile. Also check that nothing overflows horizontally at 320px.
- Mask content that changes on every load, such as timestamps, ads, and live data.
- Use a synthetic account. Keep credentials, cookies, and private data out of screenshots, DOM dumps, and traces.
- Compare only captures taken under the same setting.

## Keyboard and accessibility
1. Run axe with the `wcag2a`, `wcag2aa`, `wcag21a`, and `wcag21aa` tags. In Playwright that is `AxeBuilder.withTags()`. Run it again after you open each menu, dialog, and popover.
2. Do the critical path with the keyboard only. Focus is always visible and never hidden behind sticky UI (WCAG 2.4.11). Escape closes overlays, and focus returns to the control that opened them.
3. Targets are large enough or spaced apart (2.5.8). Anything you can drag also has a click alternative (2.5.7).
4. Zoom to 200%. The page stays readable and usable.

A clean axe run is not an accessibility pass. The keyboard pass is required.

## Gates by area
Pick the row for the area the unit touches. Each gate becomes one assertion or one written manual step with a pass or fail result.

| Area | Pass when |
|------|-----------|
| Navigation shell | Keyboard navigation works, route context stays consistent, and mobile is usable |
| Command palette | The whole flow works by keyboard, Escape closes it, and focus returns |
| Data grid | Sorting and selection are correct, focus stays stable, and it holds up with realistic row counts |
| Chart | Units are correct, it stays readable when zoomed, and a keyboard-accessible alternative exists |
| Workflow or approval | A human decision gate exists, there are no duplicate submissions, and errors are accessible |
| AI workspace | Progress is visible, the user can cancel, sources are shown, and no failure is hidden |
| Responsive | No horizontal overflow at 320px or 1440px, and touch targets work |
| Motion | The reduced-motion setting is respected, and no animation blocks a task |
| Design-to-code | Tokens are versioned, there is no undocumented token drift, and changes are approved |
| Security and privacy | Role gates are tested, and no sensitive data appears in captures |
