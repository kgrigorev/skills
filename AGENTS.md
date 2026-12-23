- Repo checks: run `scripts/check` before pushing or opening a PR; `tests/check` tests the gates.
  Read `skills/scaffold/GATES.md` before adding or changing a gate.
- Scaffolds: shared files live in `skills/scaffold/_shared`; run `scripts/sync-scaffold-shared`
  after editing them.
- Scaffold tests: `scripts/test-scaffold <stack> [attack...]` replays `tests/scaffold/<stack>/*.sh`;
  its header explains the `# expect:` lines. To leave your own toolchains untouched, run it
  through `scripts/isolated-env`.
- CI logs: `scripts/ci-log <run id> [job] [step]` prints one job or step, cleaned. `--attempt`
  reaches a re-run's earlier attempts.
- Merges: squash only. A linked GitHub stack merges with
  `gh stack merge <stack number> --yes --squash` (`skills/pull-request/GITHUB.md`).
  `skills/pull-request/scripts/land-squash-stack` lands a stack GitHub has not linked.
  `tests/pull-request/land-squash-stack` tests it, and `scripts/check` runs that test.
- Branch cleanup: `skills/pull-request/scripts/prune-merged` removes merged local branches and
  worktrees. `tests/pull-request/prune-merged` tests it, and `scripts/check` runs that test.
- Settle: `skills/settle/scripts/holds-tip` tests before a merge if a head holds the tip of the
  default branch. `frontier` and `settle` use it. `tests/settle/scripts` tests it, and
  `scripts/check` runs that test.
- PR backlog: `skills/pr-backlog/scripts/open-prs` lists a repo's open PRs by stack.
  `tests/pr-backlog/open-prs` tests it, and `scripts/check` runs that test.
- STE checker: `tests/ste100/check_ste` tests the report of
  `skills/ste100/scripts/check_ste.py`, and `scripts/check` runs that test.
- Commit messages and PR titles and bodies must pass `scripts/no-ai-attribution`, whose header
  lists the rules, among them a conventional subject of at most 72 characters. `.githooks` and the
  `attribution` workflow run it, and `scripts/test-attribution` tests it. `README.md` (Contributing)
  gives the one-time setup of the hooks and of mise.
- User setup: `user/AGENTS.md` holds the owner's user-wide instructions. `user/install` links
  them and every skill into the home folder; `tests/user/install` tests it, and `scripts/check`
  runs that test.
  `README.md` (Claude Code cloud sessions) gives the setup script of a cloud environment and the
  steps that the cloud does not run. Read it before you change `user/install`, `user/cloud-setup`,
  `user/claude-rules` or `user/claude-cloud.md`.
  `user/claude-rules` holds the rules for Claude Code only. `user/install` links them into
  `~/.claude/rules`, and `~/.claude/CLAUDE.md` keeps only the import line. In a cloud session
  it also links `user/claude-cloud.md`, the rules that only such a session needs.
  `user/install` also links the agent types of `user/claude-agents` into `~/.claude/agents`.
- Coding standards: read `CODING_STANDARDS.md` before editing or reviewing repository files.

## Agent skills

### Issue tracker

Issues are GitHub issues in `kgrigorev/skills`. See `docs/agents/issue-tracker.md`.

### Triage labels

Each triage role uses the label of the same name, such as `needs-triage`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and one `docs/adr/` at the repo root. See `docs/agents/domain.md`.
