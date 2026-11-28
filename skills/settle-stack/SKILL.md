---
name: settle-stack
description: Use when asked to settle, babysit, or review and merge a stack of open GitHub PRs that agents built for one ticket. Skip for a single PR and for building a stack.
---

# Settle a stack

You coordinate; fresh subagents review and fix, each in its own worktree. Each posts one PR comment
whose first line is a header carrying the token you gave it. You read those headers, never the
findings, and keep one table of your own: per PR the head reviewed, the counts and the comment URL.
After a restart the table is gone: begin again at step 1. Only you merge up, retarget and merge.
Without a harness that starts subagents in worktrees, say so and stop.

**Limits.** Every subagent holds your `gh` and git rights, so the write lists in the prompts are
rules, not barriers: a steered subagent can still push, post as you, or run code (a fixer's new
tests run here). CI runs on a push before any check here, so use a repo whose PR branches get no CI
secrets, or give subagents a narrow token. A header's counts are the reviewer's own claim.

Read `pull-request` first (`STACKS.md`, `GITHUB.md`): it owns merge-up, checks and the merge. Read
[`PROMPTS.md`](PROMPTS.md) before you start a subagent: it holds the prompts, the headers and how to
read one.

## 1. Stack

The owner names the top PR. Walk down with `gh pr list --head <base> --state open` until a PR's
base is the default branch. Then check each layer with `gh pr list --base <head> --state open`:
exactly the PR above it, and none above the top. Stop and report on:

- a PR that is not open, is a draft, comes from a fork (`isCrossRepository`) or is not yours
  (`author.login` against `gh api user -q .login`);
- a walk that ends on another base, a second PR on one base, or a stack of one.

Done when you hold the PRs bottom to top, each based on the one below.

## 2. Loop

**Review.** Pin each PR's `headRefOid`, `state`, `isDraft` and `baseRefName`; stop if one changed in
a way you did not make. Start one Reviewer per PR that needs one, in parallel, and wait for all. A PR
needs one the first time, when its head differs from the head its last accepted review named, and
when its last Fixer reported `rebutted` above 0. Accept a result only from a header that `PROMPTS.md`
"Read a header" returns. A missing header gets one fresh retry after the first subagent stopped,
then stops the run.

**Settled** means every PR's last accepted review named its current head and reported critical=0 and
important=0. A rebuttal stays open until a review accepts it.

**Address.** Until settled, take each PR whose last accepted review reported critical or important
above 0, bottom up and one at a time. Re-read its `headRefOid`; after a push, wait until GitHub
reports the pushed sha. Start a Fixer with that sha and the comment URL of the PR's last accepted
review, and accept its fix header as you accepted review headers. A header whose `pushed` differs
from the live head, or says `pushed=none` with `fixed` above 0, counts as missing. After each push
run `git diff --name-only --no-renames <old head>..<new head>`: a file under `.github/`, a hook
directory, `scripts/`, `mise.toml` or a lockfile stops the run for the owner. An `unclear` answer,
which includes a finding that needs another PR's lines, cannot improve by looping: finish the pass,
then stop and give the owner each comment URL.

**Merge up.** After each fixer, bottom up, merge the branch below into each layer above and push
(`STACKS.md` "Build a stack"), in your own worktree on a detached head. A conflict goes once to a
Merger; a rejected push means fetch and merge once; a second failure stops the run for the owner. A
linked stack merges up with `gh stack rebase --no-trunk` and `gh stack submit` after
`gh stack checkout <PR>` (`GITHUB.md` "Build a stack"): ask the owner before the first, and expect a
new review of every PR. Done when each layer holds the branch below (`git merge-base --is-ancestor`).

This loop replaces the pre-push review in `pull-request` "Update a PR": the next review reads every
pushed fix.

Run at most three address passes, the first and two repeats, each followed by a review. Done when the
stack is settled. A PR still above 0 after the review that follows the third pass stops the run:
merge nothing, and give the owner each PR's counts and comment URL.

## 3. Whole stack

Start one Whole-stack reviewer for problems between PRs only. Read its headers as in Review: one on
the top PR always, one on each PR that owns a problem. Treat them as reviews: Address and Merge up
for each PR above 0 (one extra pass), review each PR that needs one, then run the repo's check
command on the top branch with no other suite running.

Done when the stack is settled again and the check is green; otherwise merge nothing and report.

## 4. Merge

Merge only when the owner's message in this session names the merge; otherwise say the stack is
ready and stop. Before the first merge, repeat step 1, run `git fetch`, and check that:

- each PR head's tree (`git rev-parse <sha>^{tree}`) equals the tree of the head its last accepted
  review named;
- required checks pass: wait on pending ones as `GITHUB.md` says; a failed or never-started one
  stops the run;
- `reviewDecision` is not `REVIEW_REQUIRED` and no entry of `latestReviews` is `CHANGES_REQUESTED`.

A refusal stops the run with its message; `--admin` options and clearing a required check need the
owner's word. Merge as `pull-request` says, and repeat the tree check before each layer a flow lands
by itself.

Done when every PR is `MERGED` and the default branch's tree equals the top branch's tree
(`GITHUB.md` "Merge a stack"). Report each PR's final counts and comment URL.
