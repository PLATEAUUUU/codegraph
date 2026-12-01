# Changelog

All notable changes to codegraph-req are documented here. Each version also
ships as a [GitHub Release](https://github.com/PLATEAUUUU/codegraph/releases)
tagged `vX.Y.Z`.

codegraph-req is a fork of [CodeGraph](https://github.com/colbymchenry/codegraph),
versioned on its own from 1.0.0. For CodeGraph's release history, see its
[CHANGELOG](https://github.com/colbymchenry/codegraph/blob/main/CHANGELOG.md).

## [Unreleased]


## [1.0.0] - 2026-12-01

### Highlights

- First release of codegraph-req: CodeGraph plus a requirement graph that records what each requirement changed, so an agent starting new work can find similar past requirements and see the code they touched.
- New `codegraph req` commands and MCP tools to record, search and inspect requirements.
- Requirement search works in Chinese and English, with a custom dictionary for your own terms.
- Install with `npm i -g @zcry/codegraph-req`. The command is available as both `codegraph` and `codegraph-req`.
- Telemetry is off and cannot be turned on: this build sends no usage data.

### New Features

- `codegraph req add <id>` records a requirement. It finds every service repository with a branch named after the requirement id, takes only that branch's own commits, and stores the functions, methods and classes they added, modified or deleted, with the diff for each. It works on a folder of service repositories or on a single repository. Re-index each service on its requirement branch first so the relationships between changed symbols are accurate.
- `codegraph req add --dry-run` shows which services and branches would be recorded without saving anything, and `--services` picks or adds services by hand.
- `codegraph req update <id>` records a requirement again, for example after a bugfix landed on its branch, and `codegraph req del <id>` removes it.
- `codegraph req search --doc <file>` finds the stored requirements most similar to a PRD, most relevant first.
- `codegraph req show <id>` shows a requirement's services, commits and changed symbols with how they call each other, and `codegraph req list` lists stored requirements.
- `codegraph req history <name> --service <service>` shows every requirement that changed a function or class, newest first, and suggests matching names when the one you typed isn't found.
- `codegraph req dict add|remove|list` manages a custom dictionary of terms, such as product names and internal jargon, so Chinese text is split into the right words for search.
- MCP tools for agents: `search_requirements`, `get_requirement_changes`, `get_location_history`, `save_requirement`, `update_requirement`, `del_requirement`, `add_dict_terms`, `remove_dict_terms` and `list_dict_terms`.
- Requirement data lives in its own `.codegraph-req/` folder, separate from the code index, and is created the first time you record a requirement.

### Changes from CodeGraph

- Published on npm as `@zcry/codegraph-req`, and the standalone installers download from this fork's GitHub Releases.
- `codegraph install` sets up agents to launch `codegraph-req`, and replaces an entry a previous CodeGraph install wrote.
- Telemetry is disabled: nothing is collected or sent, `codegraph telemetry on` has no effect, and the installer no longer asks about it.
- Built on CodeGraph 1.6.2 plus the upstream fixes made after it.
[1.0.0]: https://github.com/PLATEAUUUU/codegraph/releases/tag/v1.0.0
