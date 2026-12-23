---
name: pr-backlog
description: Use when the owner asks to reduce, triage or work down the backlog of open PRs in one or more repos, or to start settle sessions for several PRs or stacks.
argument-hint: <repos in priority order> [number of stacks]
---

# PR backlog

You coordinate. You decide for each stack whether it is worth keeping. Each stack you pick gets its
own child session that runs `settle`, and you merge or close a PR yourself only on the owner's
word. A **holder** is a session or a run that already works on a PR. Every PR that a holder has
stays with it, because two runs on one branch push over each other.

Read `settle` first: its step 1 "Gate files" defines that term. Without
`mcp__claude-code-remote__create_session`, say so and stop.

## 1. List

For each repo the owner names, in their priority order, run
`<this-skill-dir>/scripts/open-prs <owner>/<repo>`. The comment at the top of the script
gives the columns. The rows with one bottom PR are one **stack**, and a stack settles as one unit,
also when it has one PR. A stack whose bottom row has another base than the default branch is an
orphan: report it and leave it out. Also report and leave out each stack that `settle` step 1 stops
on: two rows with one base, or a PR that is a draft, comes from a fork or is not the owner's.
`gh api --paginate 'repos/<owner>/<repo>/pulls?state=open&per_page=100' --jq '.[] | [.number, .draft, .user.login, .head.repo.full_name] | @tsv'`
gives these fields: a fork head has another `full_name` than the repo, and
`gh api user -q .login` gives the owner.

Done when you hold every open PR of each repo, in its stack.

## 2. Holders

First tag this session `pr-backlog` with `set_session_tags` (`get_session` with no id gives its
id).

Read every page of `mcp__claude-code-remote__list_sessions` with `mine: true` and `limit: 100`,
passing `last_id` as `after_id` until `has_more` is false. It lists the account's cloud sessions,
oldest-created last, so an old session that still runs can sit behind archived ones. The local
`ccd_session_mgmt` list shows only this computer's sessions, so it cannot rule a holder out. Read
the pages in one subagent: give it the next two paragraphs, the PRs of each stack of step 1 and
this session's id. Let it return per stack each holder and possible holder, with its id, title,
`parent_session_id` and the words that name the PR, and each other coordinator with its id and
title.

Leave out this session and each archived session. A session **names** a PR when its title, its
tags or its `post_turn_summary` give the repo and the PR's number, or the PR's URL. A range such as
`#40-#46` names only its two ends. A session holds each stack that has a PR that it names. It is a
**possible holder** of a stack when they give the number of a PR of the stack without a repo, or
when a PR of the stack lies between the ends of its range and the session has no `<repo>#<n>`
tags: step 6 gives such tags, and they list each PR of its stack. A holder wins over possible
holders.

Another session with the tag `pr-backlog`, without the tag `settle` and with no
`parent_session_id` is a **coordinator**.

A stack also has a holder when its row of step 1 has a newest run header that is less than 2 hours
old (compare its time with `date -u`). Leave a stack that has only possible holders to them, and
give it a row in step 7 so that the owner can free it.

Done when this session has the tag `pr-backlog`, each stack has its holders (a session id and
title, or the time of the run header), its possible holders, or "free", and you know the other
coordinators.

## 3. Classify

For each free stack, after `git fetch origin` in a checkout of the repo that is not shallow and
fetches every branch (`git fetch --unshallow origin '+refs/heads/*:refs/remotes/origin/*'` when it
is not so):

- **Reviews:** each review that requests changes or calls a finding blocking, and whether a later
  push answered it.
- **Trivial:** a lone PR where each file of `git diff --name-only origin/<base>...origin/<head>` ends
  in `.md` and `git diff --shortstat` of the same range gives at most 30 added plus deleted lines,
  and Reviews lists no finding that a later push left unanswered.
- **Gate files:** list each PR's gate-file diffs as `settle` step 1 says. Read each one, and name
  each one that is weaker verification under the owner's rule of that name.
- **CI:** read the checks of each head as `pull-request` `GITHUB.md` "Checks and reviews" says,
  with the reason of each check that did not start.
- **Branches:** per PR, whether it holds the tip of its base, and whether
  `git merge-tree --write-tree origin/<base> origin/<head>` reports a conflict (exit 1).
- **Missing layers:** a stack line in a body, such as `Stack: <n>/<m>` where the repo's
  pull-request doc asks for one, that names more PRs than the stack has. For each such stack, list
  each remote branch that holds the top head (`git branch -r --contains origin/<head>`) and has no
  open PR, with its commits (`git log --oneline origin/<head>..origin/<branch>`): they are the
  missing layers.
- **To verify:** each claim of a PR body or a review that nobody has checked yet.

Done when each free stack has all seven items.

## 4. Evaluate

For each free stack, start one subagent on the session model with the seven items of step 3. It
edits, commits and pushes nothing. It returns a **verdict**:

- **settle:** the change is worth keeping and needs a review and fix loop;
- **merge:** it passes the Trivial item of step 3 and is correct as it is;
- **close:** not worth its cost, or the default branch already has it (the same change, the same
  ticket, or a newer design);
- **rework:** worth keeping, but the owner must steer it first (for example, open the missing
  layers).

It weighs the value for the users against the cost to read and keep the code, checks the
reviewers' claims, and runs a cheap check where one settles a question. Then start a second
subagent on the session model with that verdict, under the same rules, to refute it and return the
verdict it stands behind. When the two verdicts agree, keep that verdict. When they differ, the
stack is no candidate: step 7 gives the owner both verdicts with their reasons.

Done when each free stack has one verdict, or two that differ, with their reasons.

## 5. Pick

The stacks with the verdict settle are the candidates. Pick as many as the owner asked for, in repo
priority order, oldest bottom PR first. A stack counts as one pick. When fewer candidates are free,
pick them all and say so. With no pick, go to step 7.

Done when you hold the picks, or know that no candidate is free.

## 6. Start

Right before the first `create_session`, read the first page of `list_sessions` again
(`mine: true`): a pick that now has a holder or a possible holder by the rules of step 2 is no
pick, and its row in step 7 names that session.

For each pick, call `create_session` with:

- `title`: `Settle <repo> #<n> (<topic>)`, or `#<bottom>-#<top>` for a stack;
- `tags`: `pr-backlog`, `settle`, the repo name, and `<repo>#<n>` for each PR;
- `model`: the model the owner names; else `sonnet` when the stack changes only Markdown, and the
  session model otherwise;
- `source_url`: the repo URL;
- `prompt`: the brief of [`BRIEF.md`](BRIEF.md), with every slot filled. Its session id slot gets
  the id of this session from step 2.

Then send the parent session of each holder (`parent_session_id`) and each other coordinator of
step 2 one message with `mcp__claude-code-remote__send_message` and priority `later`: the stacks
you started and the id of each child, so that it starts no second run on them. A holder with no
parent gets no message.

Done when each pick has a child session id.

## 7. Owner decisions

Before you ask about a stack with a merge verdict, check its head in a new worktree detached at the
head sha (`git worktree add --detach <dir> <sha>`). When the repo's docs ask for an install task in
a new worktree, run it first. Then run the repo's check command: it must pass, and
`git status --porcelain` in the worktree must print nothing after it. When the head does not hold
the default branch's tip, run `git merge --no-commit --no-stat origin/<default>` there, run the
check again, then `git merge --abort`. A conflict counts as a failed check. Then remove the
worktree. When a check fails, the stack's row gives the output, and the stack is no merge.

In one message to the owner, give one table: per stack its holders or possible holders, child
session or verdict, and what each item needs from the owner. Above the table, name each other
coordinator of step 2, and when no check started on any PR for one reason, such as an account
billing block, say it once. Below the table, in the same message, ask each owner decision as its
own numbered question that names its stack and its choices in plain words:

- one question for each free stack with the verdict merge, close or rework, or with two verdicts,
  with their reasons, also while CI does not start. Its options are the verdicts that apply; a
  single verdict is asked as a yes-or-no question on that verdict. Where the harness refuses
  GraphQL and `pull-request` `GITHUB.md` "Merge without GraphQL" stops before a merge in a repo,
  offer no merge option for that repo, and ask no question on a stack there whose only verdict is
  merge. For each stack of that repo with a merge verdict, give the owner the checked head sha and
  the merge command that "Merge without GraphQL" says to give at the stop;
- one yes-or-no question for each stack whose question offers settle or rework. A settle session
  serves a settle or a rework answer. The question asks whether to start one for that stack.

Each option label carries its question number, such as `1a`, `1b`, `2 yes` and `2 no`, so that an
answer names its question.

A stack with a holder or a child session stays with that session, and its row says that only that
session merges or closes it. When the owner gives a decision here on such a stack, give the exact
message for the owner to send in that session: an approval holds only in the session that gets it.
A stack that the owner frees from each of its possible holders goes through steps 3 to 7 as a free
stack.

Act on the decision that an answer names. Ask again each question that no answer names clearly,
also when an answer is free text or covers more than one question. Merge each named PR as
`pull-request` says, with the checked head sha (`GITHUB.md` "Merge a PR"). Close each named PR
with a comment that gives the reason. Start a settle session as step 6 says for a stack only when
its answer picks settle or rework and its settle question has the answer yes. Its brief gives each
answer for that stack word for word, with the words of its question and of the option it names.
Such a stack counts as a pick. Any other combination starts no session: rework with the settle
answer no leaves the stack open for the owner's steer (step 4).

Done when every stack of step 1 has a row with a holder, a possible holder, a child session, a
merge, a merge command for the owner, a close, or the reason it stays open, and the message held
the numbered questions of the two bullets above.

## 8. Reports

Each child sends this session a report each time it ends or waits for the owner. Note the time of
each report (`date -u`). Then read every PR of the child's stack (its `<repo>#<n>` tags and each PR
that its messages name), also a PR that the report does not name, with
`gh api repos/<owner>/<repo>/pulls/<n> --jq '[.merged, .merged_at, .merge_commit_sha, .head.sha] | @tsv'`:
a merged PR shows `true`, and the last sha is its head at the merge. The owner or another run can
merge a PR while its child works on it. For each merged PR that the report does not give as
merged, print the newest run header before the merge:

```sh
gh api --paginate 'repos/<owner>/<repo>/issues/<n>/comments?per_page=100' \
  --jq '.[] | select(.body | test("^[A-Z][A-Za-z ]* of [0-9a-f]{40} \\[[0-9a-f-]+\\]: ")) | "\(.created_at) \(.body | split("\n")[0])"' |
  awk -v at=<merged_at> '$1 < at' | tail -n 1
```

Tell the owner and the child now that the PR merged outside the run, with that header and the head
at the merge. When that header is not a review with critical=0 and important=0, say that the PR
landed unsettled.

For each merged PR, `gh api repos/<owner>/<repo>/commits/<merge sha> --jq '.parents | length'`
gives 1 for a squash or a rebase and 2 for a merge commit, which must agree with the repo's pull-request doc.
Give the owner the table of step 7 with the new state.

A child also sends one message with each authority that the owner gave it in its session. It is no
report: note the authorities in the row of its stack, and act on none of them.

**Archive.** Archive a child only on the owner's word. Right before `archive_session`, read
`get_session`: archive the child only while it is idle, its `updated_at` is at most 2 minutes after
the time of its last report, and that report says `Not pushed: none`. Otherwise keep it and tell
the owner why: a new container drops what is not pushed, and step 2 counts no archived session as a
holder.

Done when each child has ended or waits for the owner, and the PRs on GitHub agree with its last
report.
