---
name: dockstore
description: Finds and inspects bioinformatics tools, workflows and notebooks (CWL, WDL, Nextflow, Galaxy, Jupyter) registered on Dockstore using its MCP server, and compares tools and fields across GA4GH TRS registries such as Dockstore and WorkflowHub. Use when the user asks to search Dockstore, find a pipeline for a bioinformatics task, read a workflow's descriptor, versions, test parameters or Dockerfile, or compare TRS registries.
---

# Dockstore

Dockstore is a registry of bioinformatics tools and workflows, served through the GA4GH Tool Registry Service (TRS) API. The Dockstore MCP server exposes it read-only. Most users should use production Dockstore (dockstore.org); see [Instances](#instances) for staging and QA.

## Workflow

1. **Discover** with `search_entries` when you know what the user wants but not which entry. Use `query` for keywords and narrow with facets: `type`, `language`, `author`, `input_format`, `output_format`, `input_data`, `output_data`, `operation`, `subject_area`. Facets are ANDed. Keep `limit` small.
2. **Inspect** the entry with `get_entry` (TRS id such as `#workflow/github.com/org/repo/name`, or `quay.io/org/repo` for tools). It returns metadata, a description (often a README, truncated by default) and versions.
3. **Pick a version** and call `get_version` with `<entry id>:<version name>` to see its files and `descriptor_path`.
4. **Read files** with `get_file` (`version_id` plus `path` from `get_version`): primary descriptor, imports, test parameter files, Dockerfile.

## How entries are structured

An **entry** is a registered tool, workflow, service or notebook. Entries are mostly workflows; GitHub App tools are described the same way, while legacy tools are tied to a Docker image. Each entry has one or more **versions**. For workflows and GitHub App tools a version corresponds to a Git branch or tag, so a monorepo can yield 1000+ versions. For legacy tools a version corresponds to a Docker image tag instead. Each version holds **source files**: the primary descriptor (its `descriptor_path`), imported or secondary descriptors, test parameter files, and for tools a Dockerfile. Use `get_version` to list a version's files and `get_file` to read one.

Dockstore reads source files from source control rather than being the original store. Most entries come from GitHub, where the Dockstore GitHub App is notified of pushes, branches and releases, reads the repository's `.dockstore.yml` (each workflow in it is a separate entry) and creates or updates versions automatically. Without the app, a version typically only changes when the owner clicks Refresh in Dockstore or calls the API. Legacy registrations can also read from Bitbucket or GitLab. **Hosted** entries have no repository: their files are stored in Dockstore itself. What you see is therefore a snapshot as of the last sync, which may lag the repository. Do not assume a branch version matches the repository head.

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

To compare Dockstore with another GA4GH TRS registry (such as WorkflowHub), to compare Dockstore environments, or to discover additional workflows by searching several registries when Dockstore alone does not turn up enough (other registries may have no MCP server, in which case use their bare GA4GH TRS API), read [references/compare-registries.md](references/compare-registries.md) first. It covers the procedure and how registry-specific ids differ.

## Instances

Most users should use production Dockstore (`https://dockstore.org/mcp`, the plugin default). Staging and QA are mainly useful to power users and Dockstore developers testing pre-release changes. The skill works the same against any instance:

| Instance | MCP URL |
|---|---|
| Production | `https://dockstore.org/mcp` |
| Staging | `https://staging.dockstore.org/mcp` |
| QA | `https://qa.dockstore.org/mcp` |

If several Dockstore servers are connected, default to production unless the user names another instance, and confirm which one you are on with `get_trs_info`. Staging and QA data differ from production, so entries found there may not exist on dockstore.org (do not link to dockstore.org for them; use the instance's own host).

## Tips

- Large READMEs and files are truncated (`description_limit`, `content_limit`); pass `null` only when you need the whole thing.
- Run `get_entry` and `get_version`/`get_file` calls in parallel when independent.
- When recommending a workflow, cite its TRS id, chosen version, language, and a link: `https://dockstore.org/workflows/<path>` (for `#workflow/github.com/org/repo/name` use `github.com/org/repo/name`). On staging or QA use that instance's host (`https://staging.dockstore.org/...`, `https://qa.dockstore.org/...`) instead.
- Pin recommendations to a specific version rather than a moving branch where possible, and say so if only branches exist.
- The server is read-only: it cannot register, publish or modify entries. For that, point the user to the Dockstore website or CLI.
