# Fork notes (sieener)

- Upstream: https://github.com/cathrynlavery/diagram-design
- Base: `main` at `f2013f5efdaedc65706aaf4fecedce7687c1223e` (upstream 2.6.262)
- Fork: https://github.com/sieener/cathrynlavery-diagram-design, branch `fork/sieener`

## Versions and tags

Version is the upstream version plus `-sieener.N`: `2.6.262-sieener.2`. Keep it equal in `package.json`, `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `.antigravity-plugin/plugin.json`, `.qoder-plugin/plugin.json` and `.factory-plugin/plugin.json`. Tags: `v<version>` and `cathrynlavery-diagram-design--v<version>` (the installer fetches the second).

## Local edits, to re-apply after a sync

1. **Layout and manifests.** Files: `package.json` (new; no install scripts; `files` list, plus `assets/logo.svg` for the Antigravity logo), `.antigravity-plugin/plugin.json` (new), `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `.qoder-plugin/plugin.json`, `.factory-plugin/plugin.json` (plugin `name`, version, homepage and repository to the fork; the marketplace `name` and its plugin entry in `.claude-plugin/marketplace.json`, `.factory-plugin/marketplace.json` and `.agents/plugins/marketplace.json` too; author, credit and license stay upstream's). Their source `./` and lack of a version stay.
2. **Commands become skill routes.** Deleted `commands/`. Added the "Jobs" section to `skills/diagram-design/SKILL.md` mapping doctor, export, registry, the four imports and profile verbs to their `references/*.md`. Removed `/diagram-design:<command>` wording from `references/doctor.md`, `export.md`, `export-registry.md`, `import-{drawio,excalidraw,mermaid,plantuml}.md`; dropped the `commands/` bullets from `doctor.md`; removed the `commands` key from `.qoder-plugin/plugin.json`. `prompts/` (Pi templates) is kept but is not in `files`. Rules the old commands held and the references lacked were appended as plain-request sections: "Defaults and required behavior when asked" in `import-{drawio,excalidraw,mermaid,plantuml}.md`, "Asking for an export" in `export.md`, "Routing a request" in `profiles.md` (`doctor.md` already covered all).
3. **SKILL.md under 24000 bytes.** Sections moved verbatim, each leaving a pointer under the same heading number: §4, §5 (from "Semantic roles"), §6 (before the connector rules) and §8 to `references/design-rules.md`; §10 variants and check steps 5 and 6 to `references/templates-variants.md`; §11 to `references/import-workflow.md`; §12 contract and export to `references/output-and-export.md`; §13 to `references/report-problem.md`; §9 Technical and Typography to `references/taste-gate-technical.md`; the "Two script locations" paragraph to `references/script-locations.md`. Re-check `wc -c` after each upstream sync; new upstream text in `SKILL.md` goes to the matching reference.
4. **Brand never written into the install.** Files: `SKILL.md` §0 and §5, `references/profiles.md` (rewritten: marker, personal default `~/.diagram-design/default-profile`, shipped guide; `default` is the shipped guide itself, no `default.md` snapshot; no copy-over load), `references/onboarding.md` (saves a profile), `references/style-guide.md` (intro and "Customizing the skin"), `references/presets/*.md` (one line), README and `docs/cookbook.md` wording. Why: the installed copy is replaced on every install and read-only in Antigravity.
5. **Description.** `SKILL.md` frontmatter `description` rewritten as a short double-quoted string; diagrams traced from code, code analyses and PR walkthroughs go to the `archify` skill.
6. **This file and README.** `FORK.md`; README fork note and support table, Claude Code slash-command text replaced by plain requests, the file tree.

## Not changed

Root `scripts/` (maintainer-only), `prompts/`, `.agents/`, `action.yml`, docs and the maintainer verifiers under `scripts/` that still name `commands/` (they fail on this fork's layout; do not run them here). `mcp_server.py` is not registered in any CLI. Playwright stays an optional dependency.
