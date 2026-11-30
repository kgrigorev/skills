---
name: commit
description: Git commit scope and message. Use whenever you commit.
---

# Commit message

Branch commits stay short; the full story goes into the PR body, which reviewers read and the
merge keeps on `main`. The merge method is the `pull-request` skill's call.

1. **Scope.** One commit is one logical, reviewable unit. Stage only what the task changed and
   leave the owner's other changes untouched. Fold per-file, intermediate and formatting-only
   steps into the commit they belong to.
2. **Title.** Follow the repo's convention: `AGENTS.md`, a CI title check, or else
   `git log --format=%s -20`. Default: `type(scope): what changed`, at most 72 characters, with
   one of `feat fix docs refactor test build ci chore perf revert`.
3. **Body.** None when the title says it all. Otherwise one sentence on why, then at most four
   one-line points the diff does not show.
4. **No attribution.** No tool or AI credit: no agent `Co-Authored-By` trailer, no "Generated
   with" line. The message describes the change only.

Done when `git show --stat HEAD` lists only the task's files and `git log -1 --format=%B` shows a
title within the limit and a body within the budget.
