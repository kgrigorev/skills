---
name: prune
description: Prune merged branches and worktrees in every repo under a folder, on the remote too when asked. Use to clean up a folder of checkouts. For one repo use `pull-request`; to retire a repo use `archive-project`.
---

# Prune

`scripts/prune-merged` of the `pull-request` skill (below: the tool) decides what is merged, and it is the only thing that removes a branch or worktree. Its header holds the rules for each `keep`. Without the tool, stop and say so.

The top folder is the one the user names, else the current one. A request to clean it approves `--apply` for each repo below it. A request to check or report ends after step 2.

1. **Inventory.** Find each checkout below the top folder, also a checkout inside another one (`find <top> -name .git`). Count checkouts with the same `git rev-parse --git-common-dir` once, and run the tool from any of them. Read each repo's agent instructions, and leave out a repo or branch that they protect, such as an archive whose branches hold imported histories. Done when each checkout is listed as included or left out with a reason.
2. **Dry run.** Run `sh <tool>` in each included repo. Done when each has its `remove` and `keep` lines, or an error you report.
3. **Log.** Write `<top>/branch-cleanup-<YYYY-MM-DD>.tsv` with `repo`, `kind`, `name or path`, `tip` and `why it was safe`, one row for each `remove` line, with the full tip read before step 4. Add a suffix when the file exists. Done when each `remove` line has a row.
4. **Apply.** Run `sh <tool> --apply` in each repo that has a `remove` line. Drop the log row of an item that the run did not remove. A repo's `pre-push` hook also runs on each remote deletion and can take minutes per branch: run such a repo in the background and let the hook finish. Done when each `remove` line has a `removed` line or a reported error. A refused push (no rights) is reported, not retried.
5. **Remote branches**, only when the user asks for the remote too. The tool judges local branches, so give it one for each `origin` branch that has none: `git branch <b> origin/<b>`, then `sh <tool> <b>...` with those names. Leave out the default branch and long-lived branches such as `release/*` or a version. Log and apply as in steps 3 and 4. Then delete each branch you created here that the tool kept (`git branch -D <b>`). Done when `git for-each-ref refs/heads` shows none that you created.
6. **Verify and report.** Dry-run each changed repo again. Apply a new `remove` line by steps 3 and 4. Report the counts per repo, each error, each repo left out with its reason, and the `keep` lines that need the user: uncommitted changes, commits after a merged PR, a process in a worktree. Summarize the other `keep` lines by reason. Done when a dry run shows no `remove` line except those reported as errors.

Keep a worktree whose agent session is still open, even when the tool marks it `remove`: an idle session has no process in the folder. Name the branches in `--apply` to leave it out.
