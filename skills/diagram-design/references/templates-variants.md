# Templates and variants (SKILL.md §10, moved verbatim)

## 10. Templates & Variants

Every diagram ships in three variants (see `assets/`):

| Variant | File pattern | When to use |
|---|---|---|
| **Minimal light** (default) | `assets/template.html`, `example-<type>.html` | Screenshot-ready. Diagram + title. Warm paper. |
| **Minimal dark** | `assets/template-dark.html`, `example-<type>-dark.html` | Dark mode sites, slides, high-contrast posts. |
| **Full editorial** | `assets/template-full.html`, `example-<type>-full.html` | Long-form posts where the diagram is the hero. |
| **Consultant special** (quadrant only) | `example-quadrant-consultant.html` | BCG/McKinsey-style 2×2 scenario matrix. See [type-quadrant.md](references/type-quadrant.md#consultant-special-22-scenario-matrix). |

**Sketchy variant** (optional, applied to any of the above): a hand-drawn stroke filter for essays, not technical docs. See [primitive-sketchy.md](references/primitive-sketchy.md).

**Terminal variant** (optional, replaces any of the above): CLI-window chrome for dev-tool posts. Start from `assets/template-terminal.html` and follow [primitive-terminal.md](references/primitive-terminal.md); examples are named `example-<type>-terminal.html`. Not brand-tokenized, so skip it for onboarded output.

**Interactive document** (Architecture or Data flow, on request). For “interactive topology” or “explore connections”, start with [the exploration template](assets/template-explore.html). It is a complete single-file example. Keep its controller verbatim. Preserve the template’s light/dark theme switch and readable print palette when applying a project skin. Size each node for its longest rendered label plus icon and side padding. Use its rounded shape for keyboard focus and check narrow screens with the longest real names. Map role icons to component functions and match each filter’s color and line pattern to its connectors. Group runtime boundaries only when the source supports them. Use one `data-explore-root` containing one graph. Give each service group a unique `data-node` key; wrap each arrow and its label in one group with `data-from`, `data-to`, and `data-kind`. The endpoints must match node keys and every kind must have a labeled filter. Copy the template's filter, status, reset, and service-detail markup and adapt their labels to the reader's language. Keep details visible in the document and use only relationships established by the source. When generating from a project folder, derive nodes and links from the supplied code and documentation and omit secrets and environment files. Check hover, keyboard focus, pinning, following a neighbor, clearing the selection, and filtering. With JavaScript disabled or in print, verify that the complete graph and details remain readable.

**Animation** (optional presentation layer) — see [animation.md](references/animation.md). Modes are `none` (default), `reveal`, `step`, and `loop`; motion never changes the static meaning or raises the complexity budget.

## Steps 5 and 6: check and render

From "To create a new diagram" in SKILL.md §10, moved verbatim.

5. Check, then fix from the messages. From this skill's directory, run `python3 scripts/self_check.py <file>` and `python3 scripts/verify_geometry.py <file>`. Each finding names the parts by their labels, gives the measured overlap or distance in px, and says what to move where, for example `'API' (line 41) and 'Cache' overlap by 12x64px - move 'Cache' right 36px (to x=284)`. Apply each fix as written (move the box's text and its connectors with it), then run both again until they report nothing. You do not need the picture for this step.
6. Render and look. From this skill's directory, run `python3 scripts/export_png.py <file> <scratch-dir>/preview.png 1` into a temporary folder (scale `1`, so the preview is judged at real size), not beside the deliverable: this preview is not an export. Open the PNG and look for these defects: clipped or overlapping text; a label that sits away from its own connector; a connector crossing a box it does not attach to, or ending in empty space; stacked or converging connectors; uneven gaps between peers; a dense cluster beside an empty band; content cut at the viewBox edge; text too small to read at 100%. Name at least one defect, or say for each item why it does not apply; anything you would have to explain apologetically is a defect. Fix by restructuring before nudging coordinates: change the flow direction, regroup, shorten labels, merge parallel edges. Re-render after fixes, at most twice; when the image is ambiguous about geometry, trust `scripts/verify_geometry.py` over your eyes. If Playwright or its browser is missing, skip the step and write "automated checks passed; not visually reviewed" in your report.
