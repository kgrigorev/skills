---
name: settle-stack
description: Use when asked to settle, babysit, or review and merge a stack of open GitHub PRs that agents built for one ticket. Skip for a single PR and for building a stack.
---

# Settle a stack

You coordinate; fresh subagents review and fix, each in its own worktree. Each posts one PR
comment whose first line is a header, and replies with the comment's URL. You read the headers
and nothing else, so the PRs hold the ledger and a restarted coordinator rebuilds it. Only you
merge up, retarget and merge.

Read `pull-request` first (`STACKS.md`, `GITHUB.md`): it owns merge-up, checks and the merge.
[`PROMPTS.md`](PROMPTS.md) holds the prompts, the headers and the severity labels.

## 1. Stack

The owner names the top PR. Walk down with `gh pr list --head <base> --state open` until a PR's
base is the default branch. Stop and report on a PR that is not open, is a draft, comes from a
fork (`isCrossRepository`) or is not yours (`author.login` against `gh api user -q .login`); on a
second PR on one base; and on a stack of one. A GitHub-linked stack (`GITHUB.md` "Merge a stack")
changes by rebase: ask the owner before the first fix push. Note now any required check that never
started or a `REVIEW_REQUIRED` decision (`GITHUB.md` "Checks and reviews"): the merge cannot pass
either.

Done when you hold the PRs bottom to top, each based on the one below.

## 2. Loop

**Review.** Pin every PR's head (`headRefOid`) and start one reviewer per PR that needs one, in
parallel; wait for all. A PR needs one in round 1, when its head differs from the head its latest
review names, and when its latest fix header says `rebutted`. Check each reply (`PROMPTS.md` "Read
a header"); a failed check gets one fresh retry, then the PR counts as unreviewed and open.

**Settled** means every PR's latest review header names its current head and shows open Critical 0
and open Important 0. A rebuttal stays open until a fresh reviewer accepts it.

**Address.** Until settled, give each PR with open findings, bottom up and one at a time, a fresh
fixer and the review comment URLs. A finding routed to a lower PR (`routed #N` in the fix header)
goes to #N's fixer in the next pass. An `unclear` answer cannot improve by looping: finish the
pass, then stop and ask the owner.

**Merge up.** After each fixer, merge its branch into every branch above it, bottom up, in your
own worktree on detached heads, and push (`STACKS.md` "Build a stack"). A conflict goes to a fresh
fixer for the upper branch; a rejected push means fetch and merge; force-push is the owner's call.

This loop replaces the pre-push review in `pull-request` "Update a PR": the next review reads
every pushed fix.

Run at most three address passes, each followed by a review. Done when the stack is settled. A
finding still open after the third review stops the run: merge nothing, and report each open
finding with its PR and comment URL.

## 3. Whole stack

Start one fresh reviewer for problems between PRs only; it comments on the PR that owns each. Fix
them as in Address and Merge up, review the moved heads once, then run the repo's check command on
the top branch with no other suite running.

Done when the stack is settled again and the check is green; otherwise merge nothing and report.

## 4. Merge

Merge only when the request asked for it; otherwise say the stack is ready and stop. Before each
merge, check that `headRefOid` still equals the head the PR's latest review names (else review
again), its required checks are green and its `reviewDecision` is not `REVIEW_REQUIRED`. A failed,
pending or never-started required check, a missing review or a refusal stops the run with its
message; `--admin` options and clearing a required check need the owner's word. Merge as
`pull-request` says.

Done when every PR is `MERGED` and the default branch's tree equals the top branch's tree
(`GITHUB.md` "Merge a stack"). Report the PRs merged, the rebuttals accepted, and the Minor counts
with their comment URLs.
