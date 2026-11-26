# agent-skills

Claude Code plugin(s) for Dockstore (SEAB-7802).

## dockstore

Skill plus MCP server config for searching and inspecting tools, workflows and notebooks on Dockstore.

- Production MCP endpoint: `https://dockstore.org/mcp` (configured in `.mcp.json`)
- Staging endpoint (for developers/power users): `https://staging.dockstore.org/mcp`
- QA/development endpoint (for developers/power users): `https://qa.dockstore.org/mcp`

The TRS-style tools (`list_tools`, `get_tool`, ...) can also be used to compare fields and tools between multiple TRS-compatible registries.

Try locally: `claude --plugin-dir .`

### Connecting several instances

Most users only need the production default. End users working with multiple registries are more likely to pair Dockstore with another workflow registry (e.g. WorkflowHub) than with other Dockstore environments. Staging and QA are mainly for power users and Dockstore developers. To add them, or to compare instances, add extra named servers alongside the plugin's `dockstore` one (the names below are examples; tool names are prefixed with whichever name you choose, e.g. `mcp__dockstore-staging__search_entries`). Production remains the default unless you ask for another instance:

```
claude mcp add --transport http dockstore-staging https://staging.dockstore.org/mcp
claude mcp add --transport http dockstore-qa https://qa.dockstore.org/mcp
```

Other TRS-compatible registries (e.g. WorkflowHub) need their own TRS MCP server. Use `get_trs_info` on each to confirm which instance a server targets.
