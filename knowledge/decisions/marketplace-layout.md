---
type: Policy
title: Marketplace layout decisions
description: Why the marketplace keeps three registry files, both CLAUDE.md and AGENTS.md, a per-plugin copy of shared assets, and a maintenance plugin that end users never see; read before changing the repository layout or the sync surfaces.
tags: [marketplace, layout, codex, claude-code]
generated: { by: claude-code/claude-opus-5-5, at: "2026-12-08T06:01:39Z" }
verified:
  - { by: claude-code/claude-opus-5-5, at: "2026-12-08T06:02:38Z" }
status: draft
sources:
  - id: claude-md
    resource: https://github.com/mikersays/mikersays-plugins/blob/master/CLAUDE.md
    title: Repository agent guidance
    last_modified: "2026-11-26T11:46:33-08:00"
  - id: validate
    resource: https://github.com/mikersays/mikersays-plugins/blob/master/scripts/validate.py
    title: Marketplace validator
    last_modified: "2026-08-28T16:53:01-07:00"
  - id: sync-docs
    resource: https://github.com/mikersays/mikersays-plugins/blob/master/plugins/maintenance/skills/sync-docs/SKILL.md
    title: sync-docs skill
    last_modified: "2026-07-29T22:01:58-07:00"
  - id: codex-registry
    resource: https://github.com/mikersays/mikersays-plugins/blob/master/.agents/plugins/marketplace.json
    title: Codex registry (canonical path)
---

# Decisions

* **One plugin, two tools.** Each plugin carries a Claude Code manifest (`.claude-plugin/plugin.json`) and a Codex manifest (`.codex-plugin/plugin.json`). Both tools read the same `skills/<skill>/SKILL.md`. Codex ignores the Claude Code-only frontmatter keys `argument-hint`, `disable-model-invocation`, and `allowed-tools`.[^claude-md]
* **Three registry files.** `.claude-plugin/marketplace.json` serves Claude Code. `.agents/plugins/marketplace.json` is the canonical Codex path, and `.codex-plugin/marketplace.json` is a legacy fallback for Codex. The validator requires all three to list every plugin.[^claude-md][^validate]
* **Both `CLAUDE.md` and `AGENTS.md`.** Claude Code reads `CLAUDE.md` and Codex reads `AGENTS.md`. The validator fails when either is missing; its error message calls both files "required for cross-platform compatibility."[^claude-md][^validate]
* **Each plugin carries its own copy of a shared asset.** Plugins install independently and cannot share files. `gh-pages` and `bootcamp` therefore each ship `diagram-zoom.js`, `diagram-zoom.css`, and `mermaid-diagrams.md`, and the validator fails when the copies diverge.[^claude-md][^validate]
* **`maintenance` is for the owner only.** All three registries list it. `INSTALL.md`, `UNINSTALL.md`, and `docs/index.html` leave it out, and the validator exempts it from the sync-surface checks. In the Codex registry its `policy.installation` is `NOT_AVAILABLE`.[^sync-docs][^validate][^codex-registry]
* **`pr` and `slop` install by default in Codex.** Their Codex `policy.installation` is `INSTALLED_BY_DEFAULT`. The other user-facing plugins are `AVAILABLE`.[^codex-registry]
* **Manifests are the source of truth for the docs.** `/sync-docs` reads each `plugin.json`, then adds and removes entries in `README.md`, `INSTALL.md`, `UNINSTALL.md`, `docs/index.html`, and the three registry files so that they match `plugins/` on disk. It keeps the hand-tuned text of existing entries and the hand-tuned `policy` and `category` values in the Codex registries. The `install-marketplace` and `uninstall-marketplace` skills build their plugin lists at run time, so `/sync-docs` leaves them alone.[^sync-docs]
* **No build step.** The validator is stdlib-only Python 3.9+, so the repository needs no install step.[^claude-md]

[^claude-md]: Repository agent guidance
[^validate]: Marketplace validator
[^sync-docs]: sync-docs skill
[^codex-registry]: Codex registry (canonical path)
