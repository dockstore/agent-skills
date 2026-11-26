---
name: dockstore
description: Finds and inspects bioinformatics tools, workflows and notebooks (CWL, WDL, Nextflow, Galaxy, Jupyter) registered on Dockstore using its MCP server, and compares tools and fields across GA4GH TRS registries such as Dockstore and WorkflowHub. Use when the user asks to search Dockstore, find a pipeline for a bioinformatics task, read a workflow's descriptor, versions, test parameters or Dockerfile, or compare TRS registries.
---

# Dockstore

Dockstore is a registry of bioinformatics tools and workflows, served through the GA4GH Tool Registry Service (TRS) API. The Dockstore MCP server exposes it read-only. Tool names are prefixed with whatever server name was chosen at configuration time (`dockstore` in this plugin, giving `mcp__dockstore__search_entries`; other names such as `dockstore_staging_mcp` or `dockstore-qa` are possible). If several Dockstore servers are connected, default to production (dockstore.org) unless the user names another instance, and confirm the instance with `get_trs_info`. Tool names below are unqualified.

## Workflow

1. **Discover** with `search_entries` when you know what the user wants but not which entry. Use `query` for keywords and narrow with facets: `type`, `language`, `author`, `input_format`, `output_format`, `input_data`, `output_data`, `operation`, `subject_area`. Facets are ANDed. Keep `limit` small.
2. **Inspect** the entry with `get_entry` (TRS id such as `#workflow/github.com/org/repo/name`, or `quay.io/org/repo` for tools). It returns metadata, a description (often a README, truncated by default) and versions.
3. **Pick a version** and call `get_version` with `<entry id>:<version name>` to see its files and `descriptor_path`.
4. **Read files** with `get_file` (`version_id` plus `path` from `get_version`): primary descriptor, imports, test parameter files, Dockerfile.

## Query syntax

`query` and facet arguments use Lucene syntax, case-insensitive: `"variant calling"` for phrases, `AND`/`OR`/`NOT`, `-term`, `GATK*` wildcards, `haplotyp~` fuzzy. Multiple words match in any order unless joined by `OR`. Escape `+ - = && || > < ! ( ) { } [ ] ^ " ~ * ? : \` with a backslash to match literally. Regular expressions are not supported.

## TRS-style tools (alternative path)

These mirror the TRS API and are useful for enumerating or filtering by registry fields rather than keyword search:

- `list_tools`: paged listing filtered by `name`, `toolname`, `organization`, `registry`, `alias`, `tool_class`, `descriptor_type`, `checker`. `offset` is a **page number**, not an item index; follow `next_offset`. Use `limit: 1` to count matches via `total`.
- `get_tool`: one entry with a page of versions. Pass `summary: true` for monorepo workflows, which can have 1000+ versions; keep paging with `next_version_offset` until unset (pages may be short or empty before the end).
- `get_tool_version`: one version; pass `files` (a descriptor type: `CWL`, `WDL`, `NFL`, `GALAXY`, `SMK`, `JUPYTER`, `SERVICE`) to list its files.
- `get_tool_descriptor_by_path`: fetch the primary descriptor (omit `relative_path`) or any listed file. Note `version_id` here is the bare version name (e.g. `master`), unlike `get_version`.
- `get_trs_info`: which Dockstore instance the server targets and its TRS version. `local_only: true` checks the server is up without calling Dockstore.

### Comparing across registries

Because these tools follow the standard GA4GH TRS shape, they are also useful when working with several registries that support TRS (typically Dockstore alongside another workflow registry such as WorkflowHub; developers may also compare Dockstore environments). Each registry needs its own MCP server connected. To compare:

1. Call `get_trs_info` on each server to confirm the registry and TRS version.
2. Run the same `list_tools` filter on each (`limit: 1` gives `total` for a quick count comparison).
3. For a specific tool, call `get_tool` (use `summary: true` for large ones) and `get_tool_version` on each, with the same `files` descriptor type.
4. Fetch descriptors with `get_tool_descriptor_by_path` and compare contents where versions match.
5. Report differences as a table: field, value in registry A, value in registry B. Cover versions present in only one, descriptor types, checker status and file contents.

Tool ids are specific to each registry: a Dockstore id such as `#workflow/github.com/org/repo/name` is not valid on another registry, which uses its own id scheme. Look up the equivalent entry in each registry (for example with `list_tools` filters or search) and pass each server only ids from that registry. `version_id` conventions also differ between tools and registries. Treat a failed lookup caused by an id format as a mapping problem, not as the tool missing from that registry, and note such differences rather than reporting them as data mismatches.

## Instances

Most users should use production Dockstore (`https://dockstore.org/mcp`, the plugin default). Staging and QA are mainly useful to power users and Dockstore developers testing pre-release changes. The skill works the same against any instance:

| Instance | MCP URL |
|---|---|
| Production | `https://dockstore.org/mcp` |
| Staging | `https://staging.dockstore.org/mcp` |
| QA | `https://qa.dockstore.org/mcp` |

Check with `get_trs_info` which instance you are on. Staging and QA data differ from production, so entries found there may not exist on dockstore.org (do not link to dockstore.org for them).

## Tips

- Large READMEs and files are truncated (`description_limit`, `content_limit`); pass `null` only when you need the whole thing.
- Run `get_entry` and `get_version`/`get_file` calls in parallel when independent.
- When recommending a workflow, cite its TRS id, chosen version, language, and a link: `https://dockstore.org/workflows/<path>` (for `#workflow/github.com/org/repo/name` use `github.com/org/repo/name`).
- Pin recommendations to a specific version rather than a moving branch where possible, and say so if only branches exist.
- The server is read-only: it cannot register, publish or modify entries. For that, point the user to the Dockstore website or CLI.
