# agent-skills

Claude Code plugin(s) for Dockstore (SEAB-7802).

## dockstore

Skill plus MCP server config for searching and inspecting tools, workflows and notebooks on Dockstore.

- Production MCP endpoint: `https://dockstore.org/mcp` (configured in `.mcp.json`)
- Staging endpoint: `https://staging.dockstore.org/mcp`
- QA/development endpoint: `https://qa.dockstore.org/mcp`

The TRS-style tools (`list_tools`, `get_tool`, ...) can also be used to compare fields and tools between multiple TRS-compatible registries.

Try locally: `claude --plugin-dir .`
