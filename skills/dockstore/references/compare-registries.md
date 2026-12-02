# Comparing across registries

The TRS-style tools described in the "TRS-style tools" section of [SKILL.md](../SKILL.md) (`list_tools`, `get_tool`, `get_tool_version`, `get_tool_descriptor_by_path`, `get_trs_info`) follow the standard GA4GH TRS shape (see the [TRS specification and schemas](https://github.com/ga4gh/tool-registry-service-schemas)), so they are also useful when working with several registries that support TRS (typically Dockstore alongside another workflow registry such as WorkflowHub; developers may also compare Dockstore environments). Reminders from that section: `list_tools` `offset` is a page number, `get_tool` takes `summary: true` for large entries, `get_tool_version` takes `files` as a descriptor type, and `version_id` is a bare version name in `get_tool_descriptor_by_path`.

Each registry with an MCP server needs its own server connected, but other registries may or may not have one configured. If a registry has no MCP server, fall back on calling its bare GA4GH TRS API directly over HTTP using the registry's TRS base URL. The relevant endpoints are `GET /service-info`, `GET /tools`, `GET /tools/{id}`, `GET /tools/{id}/versions/{version_id}`, and `GET /tools/{id}/versions/{version_id}/{type}/descriptor` (plus `/files`); see the specification linked above for the exact schemas. MCP conveniences such as the `total` count from `limit: 1` and `summary: true` are not available there, so count by paging results and expect large entries to return all versions. The steps below then apply with API calls in place of MCP tools. To compare:

1. Call `get_trs_info` on each server to confirm the registry and TRS version.
2. Run the same `list_tools` filter on each (`limit: 1` gives `total` for a quick count comparison).
3. For a specific tool, call `get_tool` (use `summary: true` for large ones) and `get_tool_version` on each, with the same `files` descriptor type.
4. Fetch descriptors with `get_tool_descriptor_by_path` and compare contents where versions match.
5. Report differences as a table: field, value in registry A, value in registry B. Cover versions present in only one, descriptor types, checker status and file contents.

Tool ids are specific to each registry: a Dockstore id such as `#workflow/github.com/org/repo/name` is not valid on another registry, which uses its own id scheme. Look up the equivalent entry in each registry (for example with `list_tools` filters or search) and pass each server only ids from that registry. `version_id` conventions also differ between tools and registries. Treat a failed lookup caused by an id format as a mapping problem, not as the tool missing from that registry, and note such differences rather than reporting them as data mismatches.

## Discovering more workflows across registries

If a Dockstore search returns too little for the user's task, the same `search_entries`/`list_tools` filters can be run against other connected TRS registries to find additional workflows. Search each registry separately, then merge the results, noting which registry each came from and de-duplicating entries that appear in both (for example, the same GitHub repository registered twice). Cite each result with its own registry's id and link, and do not reuse an id from one registry on another.

The information returned by the Dockstore MCP tools (ids, versions, descriptor contents, source repository links) can still be used to de-duplicate against results fetched from a registry's bare API, so the lack of an MCP server there does not prevent merging.
