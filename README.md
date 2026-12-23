# skills

Reusable agent skills in the open `SKILL.md` format, plus project scaffolds with local checks and
automation for agents. The skills work with Claude Code, Codex, Cursor and other compatible
harnesses.

| Skill | What it does |
| --- | --- |
| `commit` | Keeps each commit to one logical change and writes conventional messages with short subjects and no AI attribution. |
| `pull-request` | Opens and updates GitHub PRs or GitLab MRs, manages stacked changes, and performs merges. |
| `frontier` | Ships the next ready ticket, or one named ready ticket, from the repo's issue tracker: claim, build with `implement`, run one review loop, open one PR, close, and merge when asked. |
| `ticket-backlog` | Triages every open ticket of a repo in one run, merges duplicates, closes what is not worth its cost, and applies the result after one yes from the owner. |
| `ticket-fit` | Lists the tickets that are ready now, smallest first, with a model, an effort and a measured cost for each. Reads only. |
| `settle` | Takes over an open GitHub PR or a stack of PRs: runs the review loop of `frontier` on it, fixes the findings, then merges it when asked. |
| `pr-backlog` | Works down the open-PR backlog of several repos: judges whether each free stack is worth keeping, starts one `settle` session per stack worth settling, leaves stacks that other sessions hold, and merges or closes PRs when asked. |
| `agent-loop` | Runs an unattended loop that merges a repo's tickets one at a time with writer agents, inside the limits and grants of the owner's kickoff. |
| `rush-build` | Builds a ticket set fast as throwaway code with a cheap model, uses the result, and corrects the tickets and spec from what the build found. |
| `mise` | Configures pinned tools, environment variables and mise tasks, and chooses between mise and ecosystem runners. |
| `type-design` | Makes illegal states unrepresentable and validates external input at boundaries. |
| `functional-core` | Separates decisions into pure functions from I/O in an imperative shell. |
| `test-design` | Starts with failing tests, checks outcomes and properties, and avoids mock-driven tests. |
| `audit` | Reviews a large codebase or subproject in bounded batches with parallel reviewers. |
| `fact-check` | Checks the claims in docs, PR bodies, commit messages and handoffs against the code, commands and history they describe. |
| `recommend` | Red-teams a recommendation, plan, brief or review verdict against five tests before it is sent, and names the strongest alternative. |
| `retro-lean` | Reviews a session and proposes at most 2 fixes to the agent setup that pay off in later sessions, or none. |
| `archive-project` | Moves a finished repository to an archive repository, verifies it, then retires the original after confirmation. |
| `ste100` | Writes replies and repository text in ASD-STE100 Simplified Technical English, with a dictionary and checker script. |

### Scaffolding

Each skill in `skills/scaffold/` creates a new project with agent instructions and deterministic
quality gates. A project receives pinned tool versions and one `scripts/check` entry point. The git
hook, CI workflow and Claude Code Stop hook run the same gates.

| Skill | Stack |
| --- | --- |
| `scaffold-haskell` | Haskell: cabal, Ormolu, HLint, hspec, QuickCheck. |
| `scaffold-scala` | Scala 3 with Scala CLI: scalafmt, WartRemover, munit, ScalaCheck. |
| `scaffold-rust` | Rust: Clippy, rustfmt, cargo-nextest, cargo-deny, proptest. |
| `scaffold-go` | Go: golangci-lint with gofumpt, race-detector tests, rapid. |
| `scaffold-typescript` | TypeScript on Node with pnpm: tsc, oxlint, oxfmt, vitest, fast-check, knip. |
| `scaffold-python` | Python with uv: ruff, mypy, pytest, Hypothesis, branch coverage. |
| `scaffold-cpp` | C++ with CMake and pinned LLVM: clang-tidy, sanitizers, GoogleTest, rapidcheck. |
| `scaffold-c` | C23 with CMake and pinned LLVM: clang-tidy, sanitizers, Unity, libFuzzer. |

## Install

```sh
npx skills add kgrigorev/skills -g                    # every skill, for every project
npx skills add kgrigorev/skills -s pull-request -g    # one skill
npx skills add https://github.com/kgrigorev/skills/tree/main/skills/scaffold -g    # all scaffolds
npx skills update
```

To use a clone instead, so edits take effect at once, run `user/install` in it. The script links
every skill into `~/.claude/skills` and `~/.agents/skills` (and `~/.junie/skills` when Junie is set
up). It also links `user/AGENTS.md` as the user-wide instructions for Claude Code, Codex and Junie, links each
`user/claude-rules/*.md` into `~/.claude/rules` (rules for Claude Code only; in a cloud session also
`user/claude-cloud.md`) and each
`user/claude-agents/*.md` into `~/.claude/agents` (agent types for Claude Code), turns
off Claude Code's commit and PR attribution, adds `.claude/worktrees/` to git's global ignore file
(`core.excludesFile`, else `~/.config/git/ignore`), and installs the third-party skills that
`user/global-skills` pins. The script leaves any file it would replace in place, names it and
exits 1. It also adds the SessionStart hook `user/session-start` to the Claude Code user settings. At the
start of each new session, the hook pulls the clone with `--ff-only`, runs the script again and
tells Claude Code to load the skills again, so the session gets the skills of the remote. If the
pull or the script fails, also because of a file that the script left in place, the session shows
the error and starts with the skills of the clone. Codex, Junie and a resumed session do not run the
hook: after a manual pull, run the script again. `user/AGENTS.md` holds the owner's own working
rules: put your own in it before you run the script. If you installed these skills with
`npx skills add -g`, remove them first with `npx skills remove -g -s <name> -y`.

The scaffold skills share some files. Edit them in `skills/scaffold/_shared`, then run
`scripts/sync-scaffold-shared` to copy them into each skill.

### Claude Code cloud sessions

A cloud session does not get the files of your `~/.claude`. To set up the same skills and rules
in the cloud VM, put these two lines in the setup script of the cloud environment:

```sh
git clone https://github.com/kgrigorev/skills /root/src/skills
/root/src/skills/user/cloud-setup
```

`user/cloud-setup` runs `user/install`, installs mise, and installs the tools and packages of each
of your repos that the session has. When the session has kesk and the VM's git is older than 2.45,
it also adds the git-core PPA as an apt source and installs git from it for the whole VM. The
environment settings do not live in git, so the script body lives here and the environment holds
only these two lines and your git identity.

The platform writes `/root/.gitconfig` with its own identity, thus commits get an AI author. Set
`GIT_AUTHOR_NAME`, `GIT_AUTHOR_EMAIL`, `GIT_COMMITTER_NAME` and `GIT_COMMITTER_EMAIL` in the
environment variables to your identity. Git gives these variables priority over each config file.

The cloud keeps a snapshot of the VM after the setup script. It runs the setup script again
when the setup script or the allowed hosts change, or after about two days. Thus, the rule
`user/claude-cloud.md` tells each cloud session to pull the clone and run `user/install`
before its first reply. A SessionStart hook in the user settings of the VM does not run in a hosted
environment.

The Skill tool can give the previous text of a changed skill. Thus, the session reads the
`SKILL.md` of each skill that the pull changed, also of a third-party skill that
`user/global-skills` pins. A new session loads the instructions from the clone of the snapshot,
before its pull. Thus, changed instructions apply only after the cloud makes a new snapshot.

The cloud docs do not tell all of these points. Before you use a new environment, start one
session and make sure that:

1. `/root/.claude/skills` holds the skill links, and the session lists these skills.
2. The session follows `user/AGENTS.md` (for example, it writes in STE).
3. A push from `/root/src/skills` to a new branch on GitHub works. The GitHub proxy can stop a
   push to a repo that is not attached to the session. To review past sessions in the cloud,
   attach this repo too.
4. `gh api` can open a pull request. The proxy stops GraphQL, thus `gh pr` does not work.
5. The session writes its transcript to `/root/.claude/projects/`. A session that reviews
   past sessions reads it there.

## Contributing

Commits and PR text carry no AI attribution and use conventional commit subjects of at most 72
characters. A PR title also counts the ` (#<number>)` that a squash merge adds. Only PR text can
end with the footer that a cloud session adds, and a squash merge removes it.
`scripts/no-ai-attribution` checks this in CI. To run the same check before each commit and push,
run this once:

```sh
git config core.hooksPath "$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")/.githooks"
mise trust && mise install
```

The command sets the main checkout's absolute path, also when run in a worktree. Git resolves a
relative `core.hooksPath` in each worktree, and a worktree of a branch cut before `.githooks`
existed would run no hook at all. `--show-toplevel` would name the worktree, which may be removed.

`scripts/check` runs every repo gate locally, in `.githooks/pre-push` and in CI; `tests/check` and
`scripts/test-attribution` test them.
