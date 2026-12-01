---
okf_version: "0.3"
title: mikersays-plugins knowledge bundle
description: How the mikersays-plugins marketplace for Claude Code and Codex CLI is laid out, which plugins it ships, how to add and validate a plugin, and why its layout and skills are written the way they are. Use it before you add, change, or remove a plugin or a skill in this repository.
license: MIT
---

# Subdirectories

* [decisions](decisions/index.md) - Standing rules for writing skills, and design decisions for the marketplace layout and individual plugins, with reasons; read before editing a SKILL.md or a plugin it covers.

# Playbook

* [Validate the marketplace](validation.md) - What scripts/validate.py checks, where it runs, and how to keep the shared diagram assets identical.

# Reference

* [mikersays-plugins overview](overview.md) - What the plugin marketplace is, how it is laid out, how to install its plugins, and how to add or validate a plugin.
* [Plugin catalog](plugin-catalog.md) - The 13 plugins in the marketplace, with their versions, skills, slash commands, and bundled helpers, plus the plugins that were removed; read it to find which plugin owns a skill.
