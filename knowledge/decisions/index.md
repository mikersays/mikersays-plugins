# Policy

* [Marketplace layout decisions](marketplace-layout.md) - Why the marketplace keeps three registry files, both CLAUDE.md and AGENTS.md, a per-plugin copy of shared assets, and a maintenance plugin that end users never see; read before changing the repository layout or the sync surfaces.
* [shared-browser design decisions](shared-browser-design.md) - Why the shared-browser plugin has three modes, binds only to 127.0.0.1, runs Chrome with --no-sandbox in the container, and registers its MCP server with a command instead of .mcp.json; read before changing plugins/shared-browser/.
* [Skill design philosophy](skill-design-philosophy.md) - How SKILL.md files in this marketplace are written and trimmed, and the reasons.
