# Taste gate: technical and typography checks (SKILL.md §9, moved verbatim)

**Technical:**

- [ ] From the installed skill directory, did `python3 scripts/self_check.py <file>` pass? It covers the accessible-SVG contract (`role="img"`, `aria-labelledby`, `<title>` first, filled and prefixed `<title>` / `<desc>` IDs), single-file safety, document completeness, content inside the viewBox, and motion basics.
- [ ] All six §6 connector rules hold, and no box overlaps another? From the installed skill directory, run `python3 scripts/verify_geometry.py <file>` and fix each finding as it says, then check the rest on the render-and-look PNG (§10).
- [ ] Arrows drawn before boxes, every arrow label on an opaque `fill="{paper}"` rect, legend as a horizontal bottom strip with ~60px of extra `viewBox`, no vertical `writing-mode` text?
- [ ] **`min-width` equals the viewBox width, and the SVG sits in a local `overflow-x: auto` wrapper? (Otherwise a phone scrolls the whole page — or an `overflow: hidden` ancestor clips the diagram with no scrollbar at all. See [output-spec.md](references/output-spec.md).)**
- [ ] Node origins, dimensions, gaps, padding on the 4px grid; type sizes on the role ramp?
- [ ] If animated, does the complete static/no-JS frame work, does reduced motion hide/disable playback, and is the controller copied verbatim from `assets/template-motion.html`? From a repository checkout, also run `python3 <repo-root>/scripts/verify-motion.py path/to/generated.html` plus the skin linter; from an installed skill, manually check print and static-query states on top of the self-check.

**Typography:**

- [ ] Names in Geist sans; ports, commands, and URLs in Geist Mono; page title in Instrument Serif; annotation callouts in *italic* Instrument Serif ([primitive-annotation.md](references/primitive-annotation.md)); no JetBrains Mono anywhere?
- [ ] Brand match uses exact public families/weights, verified via `getComputedStyle`; fallbacks disclosed?
