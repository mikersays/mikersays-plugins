---
type: Playbook
title: Validate the marketplace
description: What scripts/validate.py checks, where it runs, and how to keep the shared diagram assets identical.
tags: [validation, ci]
generated: { by: claude-code/claude-opus-5-5, at: "2026-12-01T14:53:46Z" }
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
  - id: workflow
    resource: https://github.com/mikersays/mikersays-plugins/blob/master/.github/workflows/validate.yml
    title: GitHub Actions validate workflow
  - id: pre-commit
    resource: https://github.com/mikersays/mikersays-plugins/blob/master/.githooks/pre-commit
    title: Pre-commit hook
---

# Run it

```bash
python3 scripts/validate.py          # stdlib only, Python 3.9+
git config core.hooksPath .githooks  # once per clone, enables the pre-commit hook
```

On success the script prints `PASS: <n> plugin(s), <n> skill(s), sync surfaces consistent` and exits 0. On failure it prints `FAIL: <n> issue(s)` with one line per issue and exits 1.[^validate]

The same check runs in two other places:

* `.githooks/pre-commit` runs it on every commit. If `python3` is missing, the hook skips the check with a warning. `git commit --no-verify` bypasses it.[^pre-commit]
* `.github/workflows/validate.yml` runs it on Python 3.12 on every push to `master` and on every pull request.[^workflow]

# What it checks

* All three marketplace JSON files parse and list every `plugins/<name>/` directory, with no duplicate entries and no orphan entries.
* Plugin names in the marketplace files are kebab-case. The Claude Code registry has `owner.name`, and each entry has a `source` and a `description`.
* Each Codex registry entry has a `source`, a `category`, and a `policy` whose `installation` is `NOT_AVAILABLE`, `AVAILABLE`, or `INSTALLED_BY_DEFAULT` and whose `authentication` is `ON_INSTALL` or `ON_USE`.
* Every string `source`, and every Codex `source.path` of type `local`, starts with `./` and contains no `..`.
* `CLAUDE.md` and `AGENTS.md` both exist.
* Each plugin has both manifests, and their `name` fields match the directory. Both manifests have a `description`, and the Claude Code manifest has a `version`. Each Codex manifest has `"skills": "./skills/"` and an `interface` object.
* Each plugin has at least one skill. Each `SKILL.md` has parseable frontmatter with a `description`, and `name` matches its directory.
* Each `agents/openai.yaml` is non-empty and has an `interface:` key.
* Each bundled `plugins/**/*.py` compiles, and any script that supports `--selftest` passes it within 120 seconds.
* Shared assets are byte-identical in every plugin that ships a copy.
* Every user-facing plugin and skill (all but `maintenance`) appears in `INSTALL.md` and `UNINSTALL.md`, and every user-facing plugin has an `id: '<name>'` entry in the `PLUGINS` array of `docs/index.html`.[^claude-md][^validate]

The validator does not check `knowledge/`.[^validate]

# Shared diagram assets

`gh-pages` and `bootcamp` each ship a copy of `diagram-zoom.js`, `diagram-zoom.css`, and `references/mermaid-diagrams.md`, because plugins install independently and cannot share files. Edit one copy, then copy it to the other. The validator fails if they diverge.[^claude-md]

[^claude-md]: Repository agent guidance
[^validate]: Marketplace validator
[^workflow]: GitHub Actions validate workflow
[^pre-commit]: Pre-commit hook
