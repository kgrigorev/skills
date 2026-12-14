---
name: pr-backlog
description: Use when the owner asks to reduce, triage or work down the backlog of open PRs in one or more repos, or to start settle sessions for several PRs or stacks.
argument-hint: <repos in priority order> [number of stacks]
---

# PR backlog

You coordinate. Each stack you pick gets its own child session that runs `settle`, and you merge
only trivial PRs yourself. A **holder** is a session or a run that already works on a PR. Every PR
that a holder has stays with it, because two runs on one branch push over each other.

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
names the repo and a PR of the stack, or the PR's URL. A range such as `#448-#467` names each PR
between. A PR number without a repo makes the session a possible holder: leave the stack to it and
say so. A stack also has a holder when a row's newest run header is less than 2 hours old
(compare with `date -u`).

Done when each stack has its holder (a session id and title, or the time of the run header), or
"free".

## 3. Classify

For each free stack, after `git fetch origin` in a checkout of the repo:

- **Trivial:** it passes the trivial test of `settle` step 2. Run its commands.
- **Gate files:** list each PR's gate-file diffs as `settle` step 1 says. Read each one, and name
  each one that is weaker verification under the owner's rule of that name.
- **CI:** read the checks of each head as `pull-request` `GITHUB.md` "Checks and reviews" says,
  with the reason of each check that did not start.
- **Branches:** per PR, whether it holds the tip of its base, and whether
  `git merge-tree --write-tree origin/<base> origin/<head>` reports a conflict (exit 1).
- **To verify:** read each PR body, and note each claim in it that nobody has checked yet.

Every free stack that is not trivial is a candidate.

Done when each free stack has all five items.

## 4. Pick

Pick as many candidates as the owner asked for, in repo priority order, oldest bottom PR first. A
stack counts as one pick, and a trivial PR counts as none. When fewer candidates are free, pick
them all and say so. With no pick, go to step 6.

Done when you hold the picks, or know that no candidate is free.

## 5. Start

For each pick, call `create_session` with:

- `title`: `Settle <repo> #<n> (<topic>)`, or `#<bottom>-#<top>` for a stack;
- `tags`: `pr-backlog`, `settle`, the repo name, and `<repo>#<n>` for each PR;
- `model`: the model the owner names, else `sonnet`;
- `source_url`: the repo URL;
- `prompt`: the brief of [`BRIEF.md`](BRIEF.md), with every slot filled.

Then tag this session `pr-backlog` with `set_session_tags` (`get_session` with no id gives its id).
Send the parent session of each holder (`parent_session_id`) one message with
`mcp__claude-code-remote__send_message` and priority `later`: the stacks you started and the id
of each child, so that it starts no second run on them. A holder with no parent gets no message.

Done when each pick has a child session id.

## 6. Trivial merges and status

In one message to the owner, give one table: per stack its holder, child session, or trivial PR,
and what each item needs from the owner. Read the diff of each free trivial PR, then ask in the
same message whether to merge it, also while CI does not start. A trivial PR with a holder stays
with the holder. Merge each one the owner names as `pull-request` says.

Done when every stack of step 1 has a row with a holder, a child session, a merge, or the reason
it stays open.
