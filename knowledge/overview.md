---
type: Reference
title: mikersays-plugins overview
description: What the plugin marketplace is, how it is laid out, how to install its plugins, and how to add or validate a plugin.
tags: [overview, marketplace]
generated: { by: claude-code/claude-opus-5-5, at: "2026-12-08T06:01:39Z" }
verified:
  - { by: claude-code/claude-opus-5-5, at: "2026-12-08T06:02:38Z" }
status: draft
sources:
  - id: claude-md
    resource: https://github.com/mikersays/mikersays-plugins/blob/master/CLAUDE.md
    title: Repository agent guidance
    last_modified: "2026-11-26T11:46:33-08:00"
  - id: readme
    resource: https://github.com/mikersays/mikersays-plugins/blob/master/README.md
    title: Repository README
    last_modified: "2026-11-26T11:46:33-08:00"
  - id: hooks
    resource: https://github.com/mikersays/mikersays-plugins/blob/master/.codex-plugin/hooks.json
    title: Codex SessionStart hook
    last_modified: "2026-04-03T10:13:35-07:00"
  - id: plugins-dir
    resource: https://github.com/mikersays/mikersays-plugins/tree/master/plugins
    title: plugins/ directory tree
  - id: license
    resource: https://github.com/mikersays/mikersays-plugins/blob/master/LICENSE
    title: Repository LICENSE
  - id: sync-docs
    resource: https://github.com/mikersays/mikersays-plugins/blob/master/plugins/maintenance/skills/sync-docs/SKILL.md
    title: sync-docs skill
    last_modified: "2026-07-29T22:01:58-07:00"
  - id: lipsync-scripts
    resource: https://github.com/mikersays/mikersays-plugins/tree/master/plugins/lipsync/scripts
    title: lipsync scripts and their PEP 723 headers
---

# What it is

A plugin marketplace for Claude Code and Codex CLI. It holds skills, slash commands, and hooks.[^claude-md] The repository has no build system, no repository-wide test suite, and no dependencies of its own. It holds Markdown, JSON, and YAML,[^claude-md] plus the Python scripts and other helpers that individual plugins ship. Most of these helpers use only the standard library, but seven `lipsync` scripts declare their own dependencies in a PEP 723 header for `uv run`.[^lipsync-scripts]

* GitHub: `mikersays/mikersays-plugins`. The default branch is `master`.
* The repository holds 13 plugins and 23 skills.[^plugins-dir] See the [plugin catalog](/plugin-catalog.md).
* The root `LICENSE` is the MIT License.[^license]

# Install

* Claude Code: `/plugin marketplace add mikersays/mikersays-plugins`, then `/plugin install <plugin>@mikersays-plugins`.[^readme]
* Codex CLI: `codex plugin marketplace add mikersays/mikersays-plugins`, then `codex plugin add <plugin>@mikersays-plugins`. Repeat the second command for each plugin.[^readme]
* Codex records the marketplace and the installed plugins in `~/.codex/config.toml`.[^readme]
* `.codex-plugin/hooks.json` defines a Codex `SessionStart` hook that runs `git pull --ff-only` in `~/.codex/plugins/mikersays/mikersays-plugins`, with a 30-second timeout.[^hooks]

# Layout

| Path | Role |
|---|---|
| `.claude-plugin/marketplace.json` | Claude Code registry of all plugins |
| `.agents/plugins/marketplace.json` | Codex registry (canonical path) |
| `.codex-plugin/marketplace.json` | Codex registry (legacy fallback) |
| `.codex-plugin/hooks.json` | Codex `SessionStart` hook (git pull on startup) |
| `plugins/<name>/` | One plugin: `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `skills/<skill>/SKILL.md`, optional `skills/<skill>/agents/openai.yaml`, and `README.md` |
| `scripts/validate.py` | Marketplace consistency check |
| `.githooks/pre-commit`, `.github/workflows/validate.yml` | Run `scripts/validate.py` on commit and in CI |
| `INSTALL.md`, `UNINSTALL.md` | Codex self-installer and uninstaller |
| `docs/index.html` | Catalog page |
| `CLAUDE.md`, `AGENTS.md` | Instructions for Claude Code and Codex. Keep both. |
| `.claude/memory/` | Distilled context from earlier Claude Code sessions |
| `knowledge/` | This OKF bundle |

The layout matches the repository structure that `CLAUDE.md` describes.[^claude-md]

# Add a plugin

1. Create `plugins/<name>/`.
2. Add `.claude-plugin/plugin.json` with `name`, `description`, and `version`.
3. Add `.codex-plugin/plugin.json` with the same fields, plus `"skills": "./skills/"` and an `interface` object (`displayName`, `shortDescription`, `category`).
4. Add `skills/<skill>/SKILL.md` with frontmatter whose `name` matches the directory. Optionally add `skills/<skill>/agents/openai.yaml` for Codex UI metadata.
5. Add a plugin `README.md`.
6. Run `/sync-docs` from the `maintenance` plugin. It updates the three marketplace files, `README.md`, `INSTALL.md`, `UNINSTALL.md`, and `docs/index.html`. Editing them by hand also works.[^sync-docs]
7. Run `python3 scripts/validate.py`.[^claude-md]

See [Validate the marketplace](/validation.md) for what the check covers, and [Marketplace layout decisions](/decisions/marketplace-layout.md) for why the layout is the way it is.

[^claude-md]: Repository agent guidance
[^readme]: Repository README
[^hooks]: Codex SessionStart hook
[^plugins-dir]: plugins/ directory tree
[^license]: Repository LICENSE
[^sync-docs]: sync-docs skill
[^lipsync-scripts]: lipsync scripts and their PEP 723 headers
