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

Read `settle` first: step 1 "Gate files" and step 2 "Trivial PR" define the terms below. Without
`mcp__claude-code-remote__create_session`, say so and stop.

## 1. List

For each repo the owner names, in their priority order, run
`bash <this-skill-dir>/scripts/open-prs <owner>/<repo>`. The comment at the top of the script
gives the columns. The rows with one bottom PR are one **stack**, and a stack settles as one unit,
also when it has one PR. A stack whose bottom row has another base than the default branch is an
orphan: report it and leave it out.

Done when you hold every open PR of each repo, in its stack.

## 2. Holders

Read every page of `mcp__claude-code-remote__list_sessions` with `mine: true` and `limit: 100`,
passing `last_id` as `after_id` until `has_more` is false. It lists the account's cloud sessions,
oldest-created last, so an old session that still runs can sit behind archived ones. The local
`ccd_session_mgmt` list shows only this computer's sessions, so it cannot rule a holder out.

A session that is not archived holds a stack when its title, its tags or its `post_turn_summary`
names the repo and a PR of the stack, or the PR's URL. A range such as `#40-#46` names each PR
between. A PR number without a repo makes the session a possible holder: leave the stack to it and
say so. A stack also has a holder when a row's newest run header is less than 2 hours old
(compare with `date -u`).

Done when each stack has its holder (a session id and title, or the time of the run header), or
"free".

## 3. Classify

For each free stack, after `git fetch origin` in a checkout of the repo that is not shallow and
fetches every branch (`git fetch --unshallow origin '+refs/heads/*:refs/remotes/origin/*'` when it
is not so):

- **Reviews:** each review that requests changes or calls a finding blocking, and whether a later
  push answered it.
- **Trivial:** it passes the trivial test of `settle` step 2, and Reviews lists no finding that a
  later push left unanswered. Run its commands.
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
subagent on the session model with that verdict, under the same rules, to refute it and return the verdict it stands behind. Keep the second
verdict.

Done when each free stack has the second verdict, with its reasons.

## 5. Pick

The stacks with the verdict settle are the candidates. Pick as many as the owner asked for, in repo
priority order, oldest bottom PR first. A stack counts as one pick. When fewer candidates are free,
pick them all and say so. With no pick, go to step 7.

Done when you hold the picks, or know that no candidate is free.

## 6. Start

For each pick, call `create_session` with:

- `title`: `Settle <repo> #<n> (<topic>)`, or `#<bottom>-#<top>` for a stack;
- `tags`: `pr-backlog`, `settle`, the repo name, and `<repo>#<n>` for each PR;
- `model`: the model the owner names; else `sonnet` when the stack changes only Markdown, and the
  session model otherwise;
- `source_url`: the repo URL;
- `prompt`: the brief of [`BRIEF.md`](BRIEF.md), with every slot filled.

Then tag this session `pr-backlog` with `set_session_tags` (`get_session` with no id gives its id).
Send the parent session of each holder (`parent_session_id`) one message with
`mcp__claude-code-remote__send_message` and priority `later`: the stacks you started and the id
of each child, so that it starts no second run on them. A holder with no parent gets no message.

Done when each pick has a child session id.

## 7. Owner decisions

In one message to the owner, give one table: per stack its holder, child session or verdict, and
what each item needs from the owner. In the same message, ask about each free stack with the
verdict merge, close or rework, with the reasons of its verdict, also while CI does not start. When no check started on any PR
for one reason, such as an account billing block, say it once above the table. A stack with a
holder stays with the holder.

On the owner's word, merge each named PR as `pull-request` says, close each named PR with a
comment that gives the reason, and start a settle session as step 6 says for each named rework
stack, with the owner's decision in its brief. A rework stack counts as a pick.

Done when every stack of step 1 has a row with a holder, a child session, a merge, a close, or the
reason it stays open.

## 8. Reports

Each child sends this session a message each time it ends or waits for the owner. For each
message, read each PR it names with `gh api repos/{owner}/{repo}/pulls/<n> --jq
'[.merged, .merge_commit_sha]'`: a merged PR shows `true`. For each merge sha,
`gh api repos/{owner}/{repo}/commits/<sha> --jq '.parents | length'` gives 1 for a squash and 2
for a merge commit, which must agree with the repo's pull-request doc. Give the owner the table of
step 7 with the new state.

Done when each child has ended or waits for the owner, and the PRs on GitHub agree with its last
report.
