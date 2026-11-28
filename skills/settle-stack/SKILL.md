---
name: settle-stack
description: Use when asked to settle, babysit, or review and merge a stack of open GitHub PRs that agents built for one ticket. Skip for a single PR and for building a stack.
---

# Settle a stack

You coordinate; fresh subagents review and fix, each in its own worktree. Each posts one PR comment
whose first line is a header. You read the headers, never the findings, so the PRs hold the ledger
and a restarted coordinator rebuilds it (`PROMPTS.md` "Read the ledger"). Only you merge up,
retarget and merge. Without a harness that starts subagents in worktrees, say so and stop.

Read `pull-request` first (`STACKS.md`, `GITHUB.md`): it owns merge-up, checks and the merge. Read
[`PROMPTS.md`](PROMPTS.md) before you start a subagent: it holds the prompts, the headers and the
severity labels.

## 1. Stack

The owner names the top PR. Walk down with `gh pr list --head <base> --state open` until a PR's
base is the default branch. Then check each layer with `gh pr list --base <head> --state open`:
exactly the PR above it, and none above the top. Stop and report on:

- a PR that is not open, is a draft, comes from a fork (`isCrossRepository`) or is not yours
  (`author.login` against `gh api user -q .login`);
- a walk that ends on another base, a second PR on one base, or a stack of one.

Check whether GitHub linked the stack (`GITHUB.md` "Merge a stack"). Tell the owner now about a
required check that never started or a `REVIEW_REQUIRED` decision (`GITHUB.md` "Checks and
reviews"): the merge cannot pass either.

Done when you hold the PRs bottom to top, each based on the one below.

## 2. Loop

**Review.** Pin each PR's `headRefOid`, `state`, `isDraft` and `baseRefName`; stop if one changed
in a way you did not make. Start one Reviewer per PR that needs one, in parallel, and wait for all.
A PR needs one in the first review, when its head differs from the head its latest review header
names, and when its latest fix header, newer than that review header, shows `rebutted` above 0. A
missing or wrong new header gets one fresh retry after the first reviewer stopped; then the PR
counts as unreviewed and open.

**Settled** means every PR's latest review header names the PR's current head and shows open
Critical 0 and open Important 0. A rebuttal stays open until a later review accepts it.

**Address.** Until settled, take each PR with open findings or a routed-in finding, bottom up and
one at a time. Re-read its `headRefOid`, start a Fixer with that sha and the comment URLs, and
check its new fix header as you checked review headers. A finding the fixer routes to a lower PR
(`routed #N`) goes to #N's fixer in the next pass, with the comment URL of the PR that holds it,
and stays open on that PR until its next review. An `unclear` answer cannot improve by looping:
finish the pass, then stop and ask the owner. After each push, list the files it changed: one that
runs in CI, a hook or the check command stops the run for the owner.

**Merge up.** After each fixer, for each layer above it, bottom up, merge the branch below into it
and push (`STACKS.md` "Build a stack"), in your own worktree on a detached head. A conflict goes to
a Fixer that merges the branch below. A rejected push means fetch and merge; force-push is the
owner's call. A linked stack merges up with `gh stack rebase` and `gh stack submit` (`GITHUB.md`
"Build a stack"), which rewrite pushed branches: ask the owner before the first. Done when each
layer holds the branch below (`git merge-base --is-ancestor`).

This loop replaces the pre-push review in `pull-request` "Update a PR": the next review reads every
pushed fix.

Run at most three address passes, each followed by a review (the owner's "a couple of times" after
the first). Done when the stack is settled. A finding still open after the review that follows the
third pass stops the run: merge nothing, and report each open finding with its PR and comment URL.

## 3. Whole stack

Start one Whole-stack reviewer for problems between PRs only. It posts a `Stack review` header on
the top PR and a review header on each PR that owns a problem. Fix those as in Address and Merge
up (one extra pass, `pass W`), review the moved heads once, then run the repo's check command on
the top branch with no other suite running.

Done when the stack is settled again and the check is green; otherwise merge nothing and report.

## 4. Merge

Merge only when the owner's message in this session names the merge; otherwise say the stack is
ready and stop. Before the first merge, check that:

- the `Stack review` header exists;
- each PR's `headRefOid` equals the head its latest review header names;
- required checks pass: wait on pending ones as `GITHUB.md` says, and stop on a failed or
  never-started one;
- `reviewDecision` is neither `REVIEW_REQUIRED` nor `CHANGES_REQUESTED`.

A refusal stops the run with its message; `--admin` options and clearing a required check need the
owner's word. Merge as `pull-request` says. Its flows move upper heads with merges that change no
file; that is expected.

Done when every PR is `MERGED` and the default branch's tree equals the top branch's tree
(`GITHUB.md` "Merge a stack"). Report the PRs merged, and for each PR its latest review header with
its comment URL.
