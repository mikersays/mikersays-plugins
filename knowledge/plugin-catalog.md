---
type: Reference
title: Plugin catalog
description: The 13 plugins in the marketplace, with their versions, skills, slash commands, and bundled helpers, plus the plugins that were removed; read it to find which plugin owns a skill.
tags: [plugins, catalog, marketplace]
generated: { by: claude-code/claude-opus-5-5, at: "2026-12-08T06:01:39Z" }
verified:
  - { by: claude-code/claude-opus-5-5, at: "2026-12-08T06:02:38Z" }
status: draft
sources:
  - id: claude-md
    resource: https://github.com/mikersays/mikersays-plugins/blob/master/CLAUDE.md
    title: Repository agent guidance, "Existing Plugins" section
    last_modified: "2026-11-26T11:46:33-08:00"
  - id: readme
    resource: https://github.com/mikersays/mikersays-plugins/blob/master/README.md
    title: Repository README, "Plugins" table
    last_modified: "2026-11-26T11:46:33-08:00"
  - id: manifests
    resource: https://github.com/mikersays/mikersays-plugins/tree/master/plugins
    title: plugins/<name>/.claude-plugin/plugin.json manifests and skills/ directories
  - id: git-log
    resource: https://github.com/mikersays/mikersays-plugins/commits/master
    title: Commit history of the master branch
  - id: shared-browser-cli
    resource: https://github.com/mikersays/mikersays-plugins/blob/master/plugins/shared-browser/scripts/shared-browser
    title: shared-browser bash CLI, usage text and command dispatch
    last_modified: "2026-11-26T11:46:33-08:00"
---

# Plugins

The `version` column comes from each `.claude-plugin/plugin.json`. The skills column lists the directories under `skills/`.[^manifests]

| Plugin | Version | Skills (slash commands) | What it does |
|---|---|---|---|
| `tech-writer` | 2.3.0 | `tech-writer` | Reviews and rewrites docs under Google's Technical Writing guidelines or strict Simplified Technical English (ASD-STE100 Issue 9), picked per document. |
| `diagram` | 1.0.0 | `diagram` | Generates interactive SVG diagrams from a description. |
| `pr` | 1.0.0 | `pr` | Creates a GitHub PR with a generated title, summary, and test plan. |
| `bootcamp` | 1.0.0 | `bootcamp` | A swarm of expert subagents builds an interactive zero-to-hero course site into `docs/` and deploys it on GitHub Pages. |
| `handoff` | 1.1.0 | `handoff` | Audits session context and persists what matters for the next agent. |
| `slop` | 1.0.0 | `slop` | Rewrites text to overuse every known AI-writing tell. |
| `gh-pages` | 1.0.0 | `gh-pages` | Builds or publishes a static site: saves it to `docs/` and enables Pages from the `docs/` folder on the default branch. |
| `okf` | 2.0.0 | `okf-init`, `okf-new`, `okf-index`, `okf-validate` | Authors, indexes, and validates Open Knowledge Format (OKF v0.3) bundles. |
| `expert` | 1.0.0 | `expert` | Rewrites a task prompt the way a top professional would approach it. |
| `end` | 1.1.0 | `end` | Checks that a session is finished and persisted before the user closes it. |
| `lipsync` | 1.1.0 | `lipsync-narrate`, `lipsync-phonemes`, `lipsync-plan`, `lipsync-sheet`, `lipsync-clip`, `lipsync-device` | Audio-driven lip sync for pixel-art characters, from narration to an MP4, a web player, or a small-screen device pack. |
| `shared-browser` | 1.0.0 | `shared-browser` | Runs one persistent Chrome that a person views through noVNC while an agent drives it over CDP. |
| `maintenance` | 1.0.0 | `sync-docs`, `install-marketplace`, `uninstall-marketplace` | Marketplace maintenance for the owner. End users do not install it. |

That is 13 plugins and 23 skills.[^manifests][^claude-md][^readme]

# Bundled helpers

Some plugins ship code next to their skills:[^claude-md]

* `tech-writer`: `skills/tech-writer/scripts/en_gb_to_en_us.py` (a dialect pass) and `skills/tech-writer/scripts/fact_check.py` (lists literals and qualifiers that a rewrite lost). Both are stdlib-only. `SKILL.md` only routes; the rules live in `rules-google.md` and `rules-ste.md`, and exactly one rule file loads per run. The plugin also ships a subagent at `agents/tech-writer.md`.[^manifests]
* `okf`: `scripts/okf.py` (stdlib, with `--selftest`) runs validate, index, and log. `references/okf-spec.md` is the condensed spec that every skill reads.
* `lipsync`: twelve standalone scripts in `scripts/`, each with `--selftest`. Seven declare their dependencies in a PEP 723 header for `uv run`. `skills/lipsync-device/assets/device/` holds the C99 player (`pn_player.h`, `pn_player.c`), the simulator source, and a PlatformIO example project with 13 native unit tests. The skills never flash a device or open its serial port without asking the user.
* `shared-browser`: the bash 3.2+ CLI `scripts/shared-browser` (`up`, `down`, `restart`, `status`, `password`, `url`, `tunnel`, `mcp`, `logs`, `uninstall`, `doctor`, `version`)[^shared-browser-cli] and `container/` with the Dockerfile. See [shared-browser design decisions](/decisions/shared-browser-design.md).
* `gh-pages` and `bootcamp`: identical copies of `diagram-zoom.js`, `diagram-zoom.css`, and `references/mermaid-diagrams.md`. See [Validate the marketplace](/validation.md).

# Removed plugins

The history holds plugins that the marketplace no longer ships:[^git-log]

* On 2026-10-21, commit `079d669` removed `roadmap`, `monograph`, `deck`, `issues`, and `ship`, and replaced `ship@` install examples with `pr@`.
* On 2026-10-21, commit `f473315` removed `plan`.

Each removal dropped the plugin directory, the marketplace entries, the docs, and the site card.[^git-log]

[^manifests]: plugins/<name>/.claude-plugin/plugin.json manifests and skills/ directories
[^claude-md]: Repository agent guidance, "Existing Plugins" section
[^readme]: Repository README, "Plugins" table
[^git-log]: Commit history of the master branch
[^shared-browser-cli]: shared-browser bash CLI, usage text and command dispatch
