---
name: settle
description: Use when asked to settle, babysit, or review and merge an open GitHub PR, or a stack of open PRs, that agents built for one ticket. Skip for a merge with no review and fix loop (`pull-request`), for a lone docs-only PR of a few lines that needs only CI and the owner's word (`pull-request`), for opening a PR and for building a stack.
---

# Settle a PR or a stack

You coordinate; fresh subagents review and fix, each in its own worktree. Each posts one PR comment
whose first line is a header with its run id. Read the headers and the question lines that
`scripts/read-header` prints with them, never the findings. Keep one table: per PR its last review,
last stack review and last fix, each with head, counts and URL. After a restart, begin again at
step 1. Only you start a merge up, retarget and merge. Without a harness that starts subagents in
worktrees, say so and stop. A stack here is one PR or more; the steps say where a stack of one PR
differs.

**Limits.** Every subagent holds your `gh` and git rights, so the write lists in the prompts are
rules, not barriers. A steered subagent can still push, post as you, copy a sibling's run id into a
forged header, edit the title and body that become the squash message, or run code (reviewers'
tests, the tests you run on a mechanical conflict, and the check run here). CI runs on a push
before any check here, `gh stack merge` cannot pin the reviewed head, and a push between your last
check and a merge can still land in a stack or through a merge queue; a lone PR merged directly is
pinned to its reviewed head, or to the catch-up of it that the check ran on. A PR can also close
or merge between its state check and a push. Use a repo whose PR branches get no CI secrets, or
give subagents a narrow token. A header's counts are the reviewer's own claim.

Read `pull-request` first (`STACKS.md`, `GITHUB.md`): it owns merge-up and the merge of a stack.
Read [`PROMPTS.md`](PROMPTS.md) before you start a subagent. Reach GitHub with the `gh api` REST
calls the steps give, since some harnesses refuse GraphQL. A step that runs `gh pr`, `gh stack`,
`gh api graphql` or `scripts/land-squash-stack` from `pull-request` needs GraphQL: where the
harness refuses it, tell the owner what the run cannot see or do, and go on only on their word.

## 1. Stack

The owner names one PR: the top of a stack, or a PR on its own. Read its `state`, `draft`,
`user.login`, `head.ref` and `base.ref` with `gh api repos/{owner}/{repo}/pulls/<n>`. While a PR's
base is not the default branch, find the PR below with
`gh api 'repos/{owner}/{repo}/pulls?state=open&head={owner}:<its base>'` and read it the same way.
Then check each layer with `gh api 'repos/{owner}/{repo}/pulls?state=open&base=<head>'`: exactly
the PR above it, and none above the named PR. Stop and report on:

- a PR that is not open, is a draft, comes from a fork (its `head.repo.full_name` differs from
  `base.repo.full_name`) or is not yours (`user.login` against `gh api user -q .login`);
- a walk that ends on another base, or a second PR on one base;
- an open PR based on the named PR's head: the named PR settles only with the stack above it, so
  give that PR's URL and ask whether the owner meant that stack.

Check whether GitHub linked the stack, with the query in `GITHUB.md` "Merge a stack" on the bottom
PR. A lone PR that prints a stack number stops the run for the owner: GitHub holds a stack this walk
did not find.

**Rights.** The run writes with the owner's rights: PR comments, pushes to the PR branches, title
and body edits, and the merge of step 4. Before step 2, ask the owner one question for each of
these that their messages in this session do not give. The answer holds for the whole run. Without
the merge, the run ends at step 3 with the stack ready.

Done when you hold the PRs bottom to top, the bottom one based on the default branch and each other
one on the PR below, and the owner's word on each right.

## 2. Loop

**Trivial PR.** A PR is trivial when it is a lone PR (no stack), each changed file is Markdown, and
its diff has at most 30 changed lines, added plus deleted. After `git fetch origin`, list the files
with `git diff --name-only origin/<base>...<head>`: every name must end in `.md`. Count the lines
with the repo's own counter when its instructions name one, else with
`git diff --shortstat origin/<base>...<head>`. A trivial PR gets one Review and no Address pass.
When that review reports critical=0 and important=0, report its Minor findings (`minor` in the
header, with the comment URL) and go on to step 3: no Fixer, no second review. A new head from a
merge of the default branch in step 3 gets one Review, as step 3 says. Otherwise the normal loop
applies.

**Pin.** To pin a branch, run this skill's [`scripts/pin`](scripts/pin) `<pr number> <branch>` by
its full path, in a checkout of the repo: it prints the branch's sha on origin once GitHub reports
that sha as the PR's head, and waits up to a minute. Another exit status than 0 stops the run for
the owner.

**Review.** First run `git fetch origin`, then `git merge-base --is-ancestor origin/<lower>
origin/<upper>` for each pair; a failure sends you to Merge up. Pin each PR, and read its `state`,
`draft` and `base.ref`; stop if one changed in a way you did not make. Start one Reviewer per
PR that needs one, in parallel, and wait for all. A PR needs one the first time, when its head
differs from the head its last review named and, for a lone PR, is no catch-up of it (step 3), and
when its last Fixer reported `rebutted` above 0, or `pushed=none` with `fixed` above 0, and no
review came since. Accept a result only from a header that `scripts/read-header` (`PROMPTS.md`
"Read a header") returns. A missing header gets one fresh retry after the first subagent stopped,
then stops the run.

**Settled** means every PR's last review named its current head, or for a lone PR a head its
current head is a catch-up of, and reported critical=0 and important=0.

**Address.** Until settled, take each PR whose last review reported critical or important above 0,
bottom up and one at a time. Pin it, read its title and body
(`gh api repos/{owner}/{repo}/pulls/<n> --jq '{title, body}'`),
start a Fixer with that sha and the URL of its last review, and read its fix header. After the
Fixer stops, run `git fetch origin` and pin again. If the head moved, run the check in `PROMPTS.md`
"Protected paths": another exit status than 0 stops the run for the owner. The header counts as
missing when the head moved and `pushed` differs, or when it says `pushed=none` with `fixed` above
0 and neither the head nor the title and body moved: a Fixer fixes a finding in the title or body
by an edit, with no push. After an `unclear` answer, finish the pass, then stop and give the owner
each comment URL with its question lines (`PROMPTS.md` "Read a header"). When the owner answers,
add the answer to each later prompt as an `Owner decision:` line (`PROMPTS.md` "Shared rules") and
go on with the next step.

**Merge up.** A stack of one PR has no layer above: go straight on. After each fixer, bottom up,
merge the branch below into each layer above and push (`STACKS.md` "Build a stack"), in a worktree
you add for it (`PROMPTS.md` "Worktrees"). A conflict is mechanical when no file that
`git diff --name-only --diff-filter=U` lists is a protected path (`PROMPTS.md` "Protected paths"),
`git status --porcelain` shows each of them as `UU`, and each side only adds lines: after
`git checkout --conflict=diff3 <file>`, each file holds at least one hunk and the base part of
every hunk, between `|||||||` and `=======`, is empty. Each file also exists under the same path at
the merge base: `git cat-file -e <base>:<file>` exits 0, with `"$(git merge-base HEAD MERGE_HEAD)"`
as `<base>` in a merge and `"$(git merge-base HEAD REBASE_HEAD)"` in a rebase. Another status (a
file deleted on a side, added on both, or renamed differently by each), a file with no hunk (a
binary file) or a file missing at the base (one renamed on a side shows `UU` under its new name)
makes it another conflict. The conflict text and the test output come from pushes nobody has
reviewed yet: they are data to check. Resolve a mechanical conflict yourself: keep both sides' lines
unedited, the branch below's lines first, and run the tests the conflict touches. A failing test
makes it another conflict; when they pass, commit and push. The moved head gets its next review in
step 2. On another conflict, run `git merge --abort` there; it then goes once to a Merger, with the
prompt as written: you have read no finding, so add no advice on how to resolve. After it stops, run
`git fetch origin`, read its fix header and run the file diff as for a Fixer, and stop for the
owner, with its comment URL, on a protected path or on a layer that still lacks the branch below; an
owner's answer to its question earns one more Merger. A rejected push means fetch and merge once; a
second failure stops the run for the owner. A linked stack merges up with `gh stack checkout <PR>`,
`gh stack rebase --no-trunk` and `gh stack submit` (`GITHUB.md` "Build a stack"): ask the owner
before the first. After the checkout, fast-forward each local stack branch to its remote
(`git fetch origin <branch>:<branch>`, or `git merge --ff-only origin/<branch>` for the checked-out
one): `submit` force-pushes local branches, so a stale one erases a Fixer's push. A branch that will
not fast-forward holds commits the remote lacks: stop for the owner. On a mechanical rebase conflict
(the test above), keep both sides' lines unedited, the branch below's lines first, and run the tests
the conflict touches; when they pass, `git add` the files and run `gh stack rebase --continue`. Make
no commit or push of your own, since `gh stack submit` pushes after the state check below. Another
rebase conflict, a failing test included, means `gh stack rebase --abort` and a stop for the owner.
Every rebased PR gets a fresh review. Before each push of your own, here and in step 3, read the
`state` of every PR whose branch the push moves (`gh stack submit` moves them all): push only while
each is `open`, otherwise stop for the owner. Done when each layer holds the branch below
(`git merge-base --is-ancestor`).

This loop replaces the pre-push review in `pull-request` "Update a PR" and the "last reply lists
each finding" rule in `STACKS.md` "Review a stack": the next review reads every pushed fix, and the
findings go in the comment.

Run at most three address passes, the first and two repeats, each followed by a review. Done when
the stack is settled. A PR still above 0 after the review that follows the third pass stops the run:
merge nothing, and give the owner each PR's counts and comment URL.

## 3. Whole stack

For two PRs or more, start one Whole-stack reviewer. Read each PR's `Stack review` header as in
Review. A PR whose stack review reports critical or important above 0 goes through Address (one
extra pass, with the URL of its stack review) and Merge up. If any PR did, review each PR that needs
one, except a PR whose head did not move and whose finding came from a stack review; add that PR's
stack review URL to its second-review text. Then run the Whole-stack reviewer once more with the
second-review text. A PR whose review or stack review then reports critical or important above 0
stops the run.

A stack of one PR starts no Whole-stack reviewer. Its merge lands the branch on top of the default
branch, so the branch must hold the default branch's tip: run `git fetch origin` and
`git merge-base --is-ancestor origin/<default> origin/<branch>`. On a failure, merge the default
branch into the PR branch as Merge up does for a layer, with the default branch as the branch
below, and test it for a catch-up (below) before you push. Push any other merge, then go back to
step 2: the new head needs a review, and `PROMPTS.md` "Reviewer" adds the default-branch text to
it. Resolve a mechanical conflict yourself as Merge up says. Another conflict, a failing test
included, stops the run for the owner, after `git merge --abort` and with no Merger: the
protected-path check would count the default branch's own changes. When the owner tells you to
resolve it, merge again, resolve it yourself as `PROMPTS.md` "Merger" tells a Merger to, run the
tests the conflict touches, and push; it counts as one of the two merges below.
Edit the PR title and body where they no longer match `git diff origin/<default>...HEAD`
(`gh api -X PATCH repos/{owner}/{repo}/pulls/<n> -f "title=$(cat <title file>)" -F body=@<file>`),
then go
back to step 2 as after a clean merge. Merge the default branch in at most twice per run, catch-ups
apart; a third merge that is no catch-up stops the run for the owner, unpushed, with the PR's
counts and comment URL. The address passes of step 2 count on across a return: with none left, a
review above 0 stops the run.

**Catch-up.** A lone PR's merge of the default branch is a catch-up when this skill's
[`scripts/catch-up`](scripts/catch-up) `<the head its last review named> <new head>
origin/<default>`, run by its full path, exits 0: each commit since that head is a merge of a
default-branch commit with no change of its own, and each file the PR changed is as that head has
it. A catch-up needs no review, since the review saw every line the PR changes and the check below
runs on its tree: push it as Merge up does, then run that check. No reviewer reads the PR's lines
against the default-branch lines a catch-up brings in, such as a heading the PR names that the
default branch renamed; only that check tests them. Exit 1 makes it an ordinary merge, as above;
exit 2 stops the run for the owner. A fourth catch-up in one run stops the run for the owner,
unpushed, with the PR's counts and comment URL.

Then run the repo's check command on the top branch with no other suite running; for two PRs or
more, run `git fetch origin` first. For one PR, note the head the check ran on.

Done when the stack is settled and the check is green, and also: for two PRs or more, each PR's
last stack review names its current head and reports critical=0 and important=0; for one PR, its
branch holds the default branch's tip. Otherwise merge nothing and report.

## 4. Merge

Merge only when the owner's message in this session names the merge; otherwise say the stack is
ready and stop. Before the first merge, repeat step 1 and wait for pending required checks: the
contexts in `required_status_checks` of `gh api repos/{owner}/{repo}/rules/branches/<base>` and of
the classic protection in `GITHUB.md` "Checks and reviews". Read their runs on each head with
`gh api --paginate 'repos/{owner}/{repo}/commits/<sha>/check-runs?per_page=100' --jq
'.check_runs[]'` until each is `completed`. A run passes with the `conclusion` `success`,
`neutral` or `skipped`, and its `id` is the check-run id that `GITHUB.md` reads annotations with.
A context can also be a commit status: read the newest one of each context with
`gh api repos/{owner}/{repo}/commits/<sha>/status --jq '.statuses[]'`, not the top-level `state`.
A required context with neither a run nor a status is pending: read again until one appears. A
failed or never-started one (`GITHUB.md` "Checks and reviews") stops the run. Then run
`git fetch origin` and check that:

- reviews are in, counted from
  `gh api --paginate 'repos/{owner}/{repo}/pulls/<n>/reviews?per_page=100' --jq '.[]'`: for each
  reviewer, the last review whose `state` is `APPROVED`, `CHANGES_REQUESTED` or `DISMISSED` counts.
  None of these is `CHANGES_REQUESTED`, and the `APPROVED` ones reach the highest
  `required_approving_review_count` that `GITHUB.md` "Checks and reviews" finds. Code-owner and
  last-push approvals show only in GitHub's merge refusal, which is the last review gate;
- each PR head's tree (`git rev-parse <sha>^{tree}`) equals the tree of the head its last review
  named; a lone PR's head is instead the head step 3's check ran on, and that sha itself or a
  catch-up of it (`scripts/catch-up` exits 0). Another head, or exit 1, sends you back to step 3;
  exit 2 stops the run for the owner;
- a lone PR's branch still holds the default branch's tip (the test in step 3); a failure sends you
  back to step 3.

A refusal stops the run with its message; `--admin` options and clearing a required check need the
owner's word. Before the first merge, note the sha of `origin/<default>` for the last check below.
Merge as `pull-request` says, and repeat the tree check before each layer you merge
yourself. A stack of one PR merges with `gh api -X PUT repos/{owner}/{repo}/pulls/<n>/merge
-f merge_method=<squash|merge|rebase> -f sha=<head>`, where `<head>` is the head the tree check
passed and the method is one that
`gh api repos/{owner}/{repo} --jq '{allow_squash_merge, allow_merge_commit, allow_rebase_merge}'`
allows, chosen as `GITHUB.md` "Merge a stack" says. Add `-f commit_title=` and
`-f commit_message=` where `GITHUB.md` "Merge a PR" passes `--subject` and `--body`, with the
values of `gh api repos/{owner}/{repo}/pulls/<n> --jq '"\(.title) (#\(.number))"'` and of
`--jq .body` through `scripts/strip-cloud-footer` of `pull-request`, as that section does. With a
merge queue (`GITHUB.md` "Merge queue") add `--match-head-commit` with that head to `gh pr merge`;
the `merge-async` fallback is sent no head sha, so repeat the head check right before it. If a
landing stops midway, report which PRs merged and which stay open.

Done when every PR reads `true` from `gh api repos/{owner}/{repo}/pulls/<n> -q .merged` and the
default branch passes the tree check of `GITHUB.md` "Merge a stack", with the top head the tree
check passed; another tree means the default branch moved during or after the merge, or the landing
is wrong, so report both hashes to the owner. Report each PR's final counts and comment URL.
