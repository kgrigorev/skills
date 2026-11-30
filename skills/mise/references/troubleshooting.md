# mise troubleshooting

Checked against mise `2026.11.15`. Start with `mise doctor` (exits 1 on a problem, names the
fix), then `mise config` (what loaded), `mise ls --current` (what's active), `which -a <tool>`
(PATH order), `mise env --paths` (the PATH entries mise adds).

## Tools or env missing in a script, CI step or agent shell

`mise activate` updates PATH and env from the shell prompt hook. Non-interactive shells
(agent Bash tools, `bash script.sh`, CI steps) have no prompt, so tools and `[env]` don't
follow `cd`. An agent keeps what its start-up shell had: the start directory's tools, or none
when it wasn't started from an activated shell. Run through mise instead:

```bash
mise x -- <cmd>
mise run <task>
eval "$(mise hook-env -s zsh)"   # once in a command: what activate does at a prompt
```

**Claude Code.** mise's tested setup (<https://mise.jdx.dev/agents.html>) is a
`SessionStart` hook in `~/.claude/settings.json` or the project's `.claude/settings.json`.
Claude Code sources `$CLAUDE_ENV_FILE` before each Bash command, so the line follows `cd`
and worktrees from one command to the next (`cd sub && node` still gets the parent's node):

```json
{ "hooks": { "SessionStart": [ { "hooks": [ { "type": "command",
  "command": "[ -n \"$CLAUDE_ENV_FILE\" ] && echo 'eval \"$(mise hook-env -s bash)\"' >> \"$CLAUDE_ENV_FILE\"; true" } ] } ] } }
```

Use `-s zsh` when Claude Code runs zsh, and an absolute mise path when `command -v mise`
fails in the agent shell. Missing tools are not installed (run `mise install`), and untrusted
config is skipped. Shims (`mise activate <shell> --shims`) are the fallback for agents
without such a file: they put `[env]` only on the tool they launch, and fail with `No version
is set for shim` where the current directory's config selects no version.

## "Config files in … are not trusted"

`mise ls`, `env`, `tasks` and `config` fail on an untrusted config; shell activation skips it
with a warning. `mise run`, `exec`, `install` and `watch` trust it implicitly.
A bare repo's worktrees share trust only after `mise trust --worktrees`. Ask the user,
then `mise trust`. To look first without trusting: `MISE_SAFE=1 mise tasks` (safe mode ignores
project `[env]` and refuses tasks and hooks). A project's `[settings]` takes effect only after
trust. Details: [configuration.md](configuration.md#trust).

## Wrong version active

Another manager or a system binary is ahead on PATH. Compare `which -a <tool>` with
`mise ls --current`; put mise's activation or shims first. `mise doctor` warns when other
paths take precedence.

## `.nvmrc` / `.python-version` / `go.mod` / `rust-toolchain.toml` ignored

Idiomatic files are opt-in per tool:
`mise settings add idiomatic_version_file_enable_tools node --local`. Node reads
`devEngines.runtime`, never `engines.node`. Go reads only `toolchain` or exact `go X.Y.Z`.
`.tool-versions` needs no opt-in.

## Install fails

- **"no versions found"** for a release under a day old: the default 24 h
  `minimum_release_age`. Pin the exact version, or set `minimum_release_age` lower.
- **"option `…` is not used by the … backend"**: remove it or move it to the right setting
  (`node.corepack` is a setting, for example). `github:`, `cargo:`, `npm:`, `pypi:`, `go:`
  and most other backends fail the install; core tools (node, python, …) and `dotnet:` warn
  "so it has no effect"; `aqua:`, `asdf:` and `vfox:` don't check it. An installed tool is
  not rechecked: `mise install --dry-run` finds these on missing tools,
  `mise install --force --dry-run <tool>` on an installed one, without installing. Both trust
  the repo, like `mise install`.
- **"the ubi backend was removed from mise"**: switch the entry to the registry shorthand or
  `github:` ([languages.md](languages.md#choosing-a-backend)). When the config already uses
  the registry name, the `ubi:` comes from `mise.lock`, and `mise lock` fails on it too.
  Delete that tool's entries there, then run `mise install --force <tool>` (the ubi build can
  still sit in the tool's install directory) and `mise lock`.
- **`--locked` fails on missing checksums or URLs**: run `mise lock` to fill the lockfile.
- **"unsupported lockfile version 5"** (or 4): a newer mise wrote the lockfile, 2026.11.15+
  for 5 and 2026.11.1+ for 4. Upgrade mise (`mise self-update`, or the package manager that
  installed it), and raise `min_version` so the next teammate gets a clear error.
- **npm provenance failure**: the package was built from a different repository than the one
  pinned in `mise.lock`. Investigate before overriding.
- **asdf-style `mise install` didn't add my tool**: `install` only installs pins. `mise use`
  adds them.

## `node = "24"` isn't the newest 24.x

A prefix resolves to the newest _installed_ match. `mise install node@24` or `mise upgrade`
fetches newer; `mise up --bump` rewrites the pin in config.

## direnv

mise `[env]` replaces direnv. Running both fights over PATH, and the maintainers won't treat
conflicts as bugs. Pick mise. `mise direnv` is deprecated and goes in 2027.10.4.

## IDEs

An IDE sees mise's tools and `[env]` only through shims or a mise extension (`mise-vscode`,
`intellij-mise`). Point it at shims (`mise activate <shell> --shims` in the login profile) or
at the stable `global` link inside each tool's install dir. Restart the IDE after switching
versions it reads at startup (`JAVA_HOME`). `mise lsp` gives editors diagnostics and
completion for `mise.toml`.

## Windows

Native Windows runs tools through shims; `mise x` and `mise run` load `[env]`. WSL behaves
like Linux. Long install paths: `experimental = true` switches new installs to the shorter
identity layout. `asdf:` plugins never run on Windows.

## Slow prompt

`mise hook-env` runs on every prompt. Profile with `MISE_TIMINGS=1 mise hook-env -s bash`; expensive
`_.source` scripts and `exec()` templates are the usual cause.
