# mise MCP server

Checked against the mise `2026.11.15` docs and by listing a 2026.11.15 server's tools and
resources. Docs: <https://mise.jdx.dev/mcp.html>.

`mise mcp` serves the active mise environment over stdio. Stable since 2026.6.6; older
versions need `MISE_EXPERIMENTAL=1` in the server's env.

## What it exposes

| Kind | Name | Does |
|---|---|---|
| resource | `mise://tools` | installed tools, version, active status (`?include_inactive=true` for all) |
| resource | `mise://tasks` | tasks with descriptions, deps, env directives; monorepo subprojects included |
| resource | `mise://env` | env var names _and values_, secrets included |
| resource | `mise://config` | active config files and project root |
| tool | `run_task` (`task`, `args`) | runs a task, returns stdout, stderr, exit status |
| tool | `install_tool` (`tool`, `version`) | installs a version (or the configured one, or latest), returns version and path; since 2026.10.5 |
| tool | `list_commands` (`include_hidden`) | every mise command with its effect: `read`, `write` or `destructive` |

`run_task` and `install_tool` refuse any untrusted project config. Resource reads fail with
`Failed to load config` only when the config needs trust (`[env]`, templates, tool options).
An MCP call never grants trust; the user runs `mise trust` first. `run_task` has no stdin and
sets `MISE_YES=1`, so it answers mise's own prompts; gate which tasks may run with the
client's tool approvals. Resources load config once, so restart the server after editing
`mise.toml` or tasks; `run_task` always uses the current files.

The CLI still owns: config writes (`mise use`, `mise set`, `mise tasks add`), version queries
(`mise ls-remote`, `mise latest`), locking, upgrades, trust.

## Wiring it into Claude Code

The server serves the directory it starts in; `--cd <dir>` overrides that.

- **Shared, in the repo's `.mcp.json`:** the plain command serves the directory Claude Code
  starts it in, which its docs don't pin down; check that `mise://config` names this
  checkout's root. It needs `mise` on the `PATH` Claude Code starts with.

  ```json
  { "mcpServers": { "mise": { "command": "mise", "args": ["mcp"] } } }
  ```

- **This checkout, just you** (local scope, the `claude mcp add` default, stored under this
  directory's path, so each worktree needs its own entry): an absolute mise path, for a
  Claude Code started from the Dock or an IDE without the shell's `PATH`. `command -v mise`
  prints just `mise` where `mise activate` defined a shell function, so look up the binary:

  ```bash
  claude mcp add mise -- "$(type -P mise 2>/dev/null || whence -p mise)" --cd "$PWD" mcp
  ```

- **Untrusted repo:** add `"env": { "MISE_SAFE": "1" }`. `mise://env` then returns no project
  values and `run_task` fails, while tools, tasks and config still list.

## MCP or the CLI

Reach for MCP when it is already wired: structured reads of tools, env and config without
parsing text, task runs with clean stdout/stderr/exit capture, and `list_commands` to check a
command's effect before running it. Everything else, and every session where the server isn't
configured, goes through Bash: `mise ls --json`, `mise tasks ls --json`, `mise env --json`,
`mise run`.
