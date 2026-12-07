# Autosheet plugin package

Autosheet connects to the hosted MCP endpoint `https://mcp.autosheet.com/mcp`. The Codex marketplace installs the Agent Plugins package from the repository root. The Claude marketplace and directory use the generated `claude/` package, which contains only its manifest, listing icon, skills, and license. Archives for other clients are attached to each release on GitHub.

## Layout

```text
<repo root>/
├── plugin.json                  Agent Plugins 1.0 manifest; OpenAI listing under extensions.com.openai
├── mcp.json                     Agent Plugins 1.0 MCP config, streamable-http
├── .claude-plugin/
│   ├── plugin.json              Claude Code manifest, MCP server declared inline
│   └── marketplace.json         Claude Code marketplace, plugin source "./claude"
├── .agents/plugins/
│   └── marketplace.json         Codex marketplace, plugin source "./"
├── claude/                      generated Claude package, isolated from docs and OpenAI assets
│   ├── .claude-plugin/          plugin.json and the only image: icon.png
│   ├── skills/                  identical to the shared skills
│   └── LICENSE
├── assets/                      OpenAI and Agent Plugins listing icons
├── skills/                      shared by every client, when present
├── docs/plugin.md               this file
├── README.md
└── LICENSE
```

## Who reads what

| Client | Files read | How it gets the package |
| --- | --- | --- |
| Claude Code | `claude/.claude-plugin/plugin.json`, `claude/skills/` | The `autosheet` marketplace in this repository |
| Claude directory | Manifest, icon, skills and license under `claude/` | Repository path `claude`, tracking `main` |
| Codex | `plugin.json`, `mcp.json`, `skills/` | The `autosheet` marketplace in this repository |
| Other Agent Plugins 1.0 clients (VS Code, Cursor, GitHub Copilot, Kiro, …) | `plugin.json`, `mcp.json`, `skills/` | `autosheet-agent-plugin-<version>.zip` from the release. Don't point the client at the repository root, which also holds the marketplace manifests |

The release process generates `claude/` from exactly the same files as
`autosheet-claude-plugin-<version>.zip`. Documentation screenshots and OpenAI assets
remain outside that directory. Do not edit the generated package directly.

For end-user setup in any client, see the [README](../README.md).
