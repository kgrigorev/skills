---
name: pull-request
description: Open, update or merge a GitHub pull request or GitLab merge request. Use when you open or merge a PR or MR, edit its title or description, push fixes for review findings, split work into stacked PRs, or review a stack of PRs.
---

# Pull request

A PR here is a GitHub pull request or a GitLab merge request (MR). The PR body is the lasting
record of why the change exists (the merge puts it on the default branch), and reviewers skim it.
Keep it short.

## Platform

Before the first command, find the platform and read its file: [`GITHUB.md`](GITHUB.md) or
[`GITLAB.md`](GITLAB.md). `GH_HOST` names GitHub; `GITLAB_HOST`, `GL_HOST` or `GITLAB_URI` names
GitLab. Otherwise the host in `git remote get-url origin` decides: `github.com`, `*.github.com`
and `*.ghe.com` are GitHub; `gitlab.com` and `*.gitlab.com` are GitLab. For any other host, run
`gh auth status --hostname <host>` and `glab auth status --hostname <host>`, or (when an SSH
alias hides the API host) `gh repo view` and `glab repo view`; the one that exits 0 names the
platform. When neither does, ask the owner. Done when you have read the platform file; it holds
every `gh` and `glab` command.

## Open a PR

1. **Scope.** One concern. Name the PR's reviewer first, because the reviewer sets the budget:
   - **Human review:** the owner's words, your brief or the repo's docs say that a person reviews
     the PR. The budget is the repo's own line counter and size limit when it names them (in its
     `AGENTS.md`, its scripts or its CI size job). For what it does not name, use these: aim for
     about 200 changed lines and at most about 20 files; a PR may grow to 300 lines to keep one
     concern whole, and only its own tests take it past 300.
   - **Agent review:** every other PR. The budget is one whole concern in one PR, its tests and
     docs included, at any line count. Size it so that one fresh reviewer agent can read the
     whole diff and the code it touches, run its tests and check each claim critically. When one
     reviewer cannot do that, split the work into smaller concerns.

   Without a repo counter, count with `git diff --stat -C --diff-filter=d origin/<base>...HEAD`,
   where the base is the default branch, or the branch below in a stack: added plus deleted
   lines, tests included. Pure deletions (`--diff-filter=d`), moves and copies (`-C`) already
   count as zero; leave generated files and lockfiles out with `':!<path>'` pathspecs. Split a PR
   that spreads over several unrelated directories, whatever its size and reviewer. For work over
   the budget read [`STACKS.md`](STACKS.md) and split it. Done when you have named the reviewer
   and each PR is one concern within its budget.
2. **Template.** Read the repo's PR template now, even if you read it earlier; the platform file
   says where it lives. It is the format. Fill its slots in order and add no sections. Decision
   lines (step 4) are not a section. Without a template, write three short paragraphs of prose:

   ```
   <what the PR does, starting with a verb: "Adds ...", "Makes ...", "Splits ...">

   <why it should exist: the problem it solves or the value it adds>

   <what a reviewer needs beyond the diff: how you checked it, a risk that is not obvious,
   anything you did not verify>
   ```

3. **Title.** Follow the repo's convention: `AGENTS.md`, a CI title check, a title rule in the
   platform's settings, or else `git log --format=%s -20`. Default: `type(scope): what changed`,
   at most 72 characters with the ` (#<number>)` that a squash merge adds.
4. **Body.** Write for a human who reads it once, in **plain** words: say what changes for the
   people who use the code ("Every test file runs, wherever it is"), rather than which settings
   or flags moved. Each paragraph is one or two sentences, and a template slot holds one line
   unless the template gives it its own limit, such as a sketch of at most 10 lines. State the
   reason in general terms, as it will still read after the merge, rather than the story of how
   the need came up. Leave out what the diff and the repo's files already show: file lists (name
   a file only when the reader must find it), code, renames, lists of details. Use a bullet list
   only for a real list of parallel items. Name each edited existing test in one line that does not
   count in the word limit. When the change relies on an open PR outside its
   stack, such as a PR in another repo, open this PR after that PR merges if you can. If you
   cannot, end the body with the line `Merge after <PR URL>`. When your instructions ask for
   decision lines, put them in the template's slot for them. With no template or no such slot,
   put them after the last slot or paragraph and before a `Merge after` line. Then reread the body
   and delete every sentence a reviewer would not miss. Done when the body without its
   decision lines is about 60 to 100 words and each slot is within its limit.
5. **Create.** In a public repo, check before the first push that the commit messages, the diff
   (test data, code comments), the title and the body use generic examples only: no ticket IDs,
   internal repo or host names, or real version numbers. Then push the branch and open the PR
   with the platform file's create command, assigned to you. No tool or AI attribution. Done when
   you have reported the PR URL and, in a public repo, none of them names a ticket, an internal
   repo or host, or a real version.

## Update a PR

Push to a PR only while it is open: read its state first, as the first step of "Merge a PR"
does. A merged PR's branch may already be deleted, and a push then recreates it outside any PR.

Before you push commits that fix review findings, review the commits since the last reviewed one
against those findings. Rerun the review that found them when an agent ran it (its skill or
reviewer subagent, given the findings); otherwise review the range yourself. Done when each
finding is resolved and the range raises no new one.

After new commits, check that the title and body still match the diff. Fix them with the
platform file's edit command, under the same rules.

## Merge a PR

First read the PR's state with the state read of the platform file's merge section. If the
platform reports the PR as merged, report its merge commit and stop: the work is done, so run no
check, review or merge command for it. Otherwise continue below.

On GitHub, follow [`GITHUB.md`](GITHUB.md) "Checks and reviews" to verify required checks and
reviews before merging.

Merge only when the owner asks, with the checks green and the reviews in. A PR whose body has a
`Merge after <PR URL>` line merges only after that PR is merged. The repo's own merge rules come
first: its PR doc, `AGENTS.md` or contributing guide, and the methods its settings allow (the
platform file shows how to read them). When the PR edits an existing test, a reviewer that did not
write the edit must first say that no test gets weaker. For a weaker test, the owner approves the
exact diff.

Without rules, squash a PR that was never part of a stack. A stacked PR (its base is another
branch, or another open PR targets its branch) merges by [`STACKS.md`](STACKS.md), and so does
the rest of its stack once the lower layers land. When the platform refuses a merge, report its
message.

Pass the PR's body (and its title where the platform file says to) as the merge commit's message.
Leave the message to the platform when the repo's docs say to, when the project sets its own
commit message template, or when the merge path takes no message (the platform file names those).
Done when the platform shows the PR as merged.

## Clean up

After a merge, and when old branches or worktrees pile up, run
[`scripts/prune-merged`](scripts/prune-merged) from any folder of the repo. It removes only a
local branch, worktree or remote branch that it can prove merged, and it prints the reason for
each item that stays.

```sh
sh <this-skill-dir>/scripts/prune-merged                   # dry run: lists every item, removes nothing
sh <this-skill-dir>/scripts/prune-merged --apply <branch>  # removes the branch of the merged PR
```

Run `--apply` without a branch only when the owner asks to clean up the whole repo. Done when
`git branch --list <branch>` prints nothing, or you have told the owner the "keep" reason that the
script printed for it.

## Stacks

To build, update, review or merge a stack of PRs, read [`STACKS.md`](STACKS.md).
