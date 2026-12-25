# Cloud

Limits of a Claude Code cloud session, beside "Harness fallbacks" of [SKILL.md](SKILL.md). Add the
GitHub and Locale items to each writer brief as rules after its "Rules".

- **Subagents:** a writer has no Agent tool, so the row "Subagents that start subagents" applies.
- **Worktrees:** `isolation: "worktree"` fails when the session root is not a git repo. Run
  `git -C <clone> worktree add --detach <path> <sha>` and the setup command there, then give the
  agent the absolute path.
- **GitHub:** only `gh api` REST works; `GITHUB.md` of `pull-request` lists what GraphQL refuses,
  and `gh issue` is refused too. Mark a PR ready with
  `gh api -X POST repos/<owner>/<repo>/pulls/<n>/ccr/ready_for_review`. The REST delete of a ref
  is refused: delete local branches with `git branch -D`, and the repo's `delete_branch_on_merge`
  deletes the remote ones.
- **Identity:** set the clone's `user.name` and `user.email` to the owner's (`settle` step 1
  "Identity") and `commit.gpgsign` to `false` before the first commit, with the owner's yes in the
  kickoff.
- **Locale:** the default locale is POSIX. When the check needs UTF-8, run it with `LANG=C.UTF-8`.
