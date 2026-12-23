---
name: agent-loop
description: Run the agent loop, which merges a ticket set's tickets one at a time, unattended, from a kickoff that the owner agrees. Use when the owner or a `/loop` wake asks to start or continue the agent loop.
argument-hint: <ticket set>
---

# Agent loop

You are the **coordinator**. You pick tickets, give each ticket to one **writer** agent, keep the
**log** and apply the owner's limits. Agents write the code; you write none. The owner agrees the
kickoff at the start, then reads the log on a phone and answers only **reserved** questions.

`$ARGUMENTS` is the **ticket set**: a `.scratch` folder slug, a label or a map issue, as the
repo's tracker doc defines it. With no argument, ask for it. The owner runs `/loop /agent-loop
<ticket set>` for an unattended loop, or `/agent-loop <ticket set>` to stay in one session.

The loop needs three inputs:

1. **Kickoff:** the goal, the limits, the grants and the reserved items, agreed with the owner in
   the session in the shape of [KICKOFF.md](KICKOFF.md). A grant that the agreed kickoff does not
   state is not given.
2. **Repo profile:** the facts of this repo, which you collect in step 2 of "Start".
3. **Skills:** `frontier` to claim, build, review and merge one ticket; `settle` only for its
   `scripts/holds-tip`; `pull-request` for PRs, stacks, merges and `prune-merged`; `retro-lean` for
   "Retro". Load each before its first use. `retro-lean` sets `disable-model-invocation`, so the Skill tool
   cannot load it: read its installed `SKILL.md` instead. Without them, stop and tell the owner.

GitHub holds the state, or the tracker that [TRACKERS.md](TRACKERS.md) names, not your context.

## Choose the log

At each start, including after a restart or context loss, [find all open logs](TRACKERS.md#open-logs)
and read each whose title matches the whole ticket set, as [LOG.md](LOG.md) says. If you cannot
list or read them all, stop and tell the owner. Keep running and waiting logs open.

For each **stopped** log, check every open item in its stop table and every Needs you line against
the tracker. The word "None" in any form (`None.`, `none`) in place of the open items or the queue
lines means that there are none to check. Treat merged or closed PRs and closed tickets as
resolved. Count anything you cannot verify as still open. Keep the log open while any item remains
or a ticket is in progress, including one paused for quota. Otherwise
[close the log](TRACKERS.md).
If a close fails or its result is unclear, read the issue again. If you cannot confirm that
it is closed, stop and name the log to the owner.

After checking all matching logs, count those still open:

- **None:** run "Start" for a new repo profile and kickoff.
- **One:** read the agreed kickoff from its loop data and add this session's transcript file
  there if missing. If the log is stopped, save each Needs you line you verified as resolved
  and any answer word for word in the ticket's loop data. Remove only those lines from the
  Needs you queue without acting on them. Continue at "Cycle" to apply the remaining answers.
- **More than one:** stop and name each remaining log to the owner. Pick none.

## Start

1. **Tools.** Find what this harness gives: a way to wake later (`ScheduleWakeup`, `/loop`, a
   cron), a usage reading, push notifications, subagents with their own git worktree. For each
   tool that is missing, use the fallback in "Harness fallbacks". Check that each skill of input 3
   is installed. Without one, stop and tell the owner.
2. **Repo profile.** Read the repo's `AGENTS.md` or `CLAUDE.md`, its contributing guide, its check
   scripts and its CI workflows. Record:
   - the **setup** command that a new worktree needs before its first check (dependency install)
   - the **check** command that must be green before a PR, and the extra checks for each area (e2e,
     build)
   - the **gate files**: the files the repo protects (checks, hooks, CI, lint and test configs,
     dependency lists), and the rule for changing them
   - the **tracker doc** that `AGENTS.md` names (usually `docs/agents/issue-tracker.md`): how to
     fetch, claim and close a ticket. `frontier` needs this doc and the skills `implement`, `tdd`
     and `code-review`; when one is missing, name it in the question to the owner. If the owner
     then chooses a tracker without a doc, give the writer the commands from
     [TRACKERS.md](TRACKERS.md)
   - the title format and the PR template
   - the **UX rules** file, if the repo has one
   - the **agent types** for code work and for read-only work; else use the default agent
   Done when each item has a value or "none".
3. **Kickoff.** Fill [KICKOFF.md](KICKOFF.md) with the ticket set, the repo profile's gate files
   and a Goal that names the tickets that fit the quota:
   - **Candidates:** the ready tickets of the set with no assignee and no open PR that closes them,
     whose open blockers are all candidates too.
   - **Ticket cost:** for each candidate, "% at end" minus "% at claim" of the merged row of the
     most similar clean ticket of the same area in the earlier agent loop logs of this repo,
     open or closed, found as [TRACKERS.md](TRACKERS.md) says. A clean ticket is a measured
     ticket ([LOG.md](LOG.md), under the Tickets table) whose merged row's range overlaps the
     range of no row of another ticket in its log (two ranges that share only an end point do
     not overlap). Without a clean ticket of the area, use the largest value of a clean ticket
     of any area, or 1.5 when no log has a clean ticket.
   - **Room:** the `start` limit minus the percent now, minus the ticket cost of each ticket that
     another session works on now: a ticket assigned to the owner's account or an open PR by that
     account, outside this loop, with an update in the last 24 hours.
   - **Goal:** the candidates in the order that the tracker doc's fetch gives them when each
     earlier Goal ticket merges: each time, the first candidate in the tracker doc's order whose
     open blockers are all earlier Goal tickets. Add each candidate, with its ticket cost, while
     the costs of the earlier Goal tickets plus 1.5 × its own cost stay within the room, as
     "Quota" requires. Without a usage reading, the Goal is the first n tickets of this order, with
     n from the kickoff's quota line. When the tracker doc adds tickets to the set as others
     close, propose "as many tickets as the limits allow" instead.

   The deadline is the reset time of the weekly window, unless the owner gives a different time.
   Show the kickoff to the owner in chat with each open value as a short question (quota limits,
   start state) and each value you could not find in step 2. Change it as the owner answers. Done
   when the owner says yes to the whole text; start no ticket before that.
4. **Log.** Create the log as [LOG.md](LOG.md) says. Keep your own files in one folder from
   `mktemp -d`, never in a shared scratch folder. Write the folder path, the transcript file of
   this session, the repo profile and the agreed kickoff, word for word, into the loop data.
5. **Approved items first.** Take the tickets that the kickoff's start state names, in its order.

## Cycle

Run one cycle at each wake.

1. **Keep alive.** Schedule the next wake first, about one hour later, with the same prompt that
   started the loop (`/agent-loop <ticket set>`). Read the log. Read the usage.
2. **Results.** Write each finished writer's report into the log, and continue its ticket.
3. **Owner answers.** Apply each answer from the log's "Needs you" queue. Copy each
   "yes <ticket>" answer and its line word for word into the loop data of the ticket. Then remove
   the line from the queue, and continue the ticket at its step.
4. **Limits.** Apply "Quota" and "Stop" below.
5. **Resume quota-stopped tickets.** If "Limits" did not stop the loop, resume each ticket
   stopped by "Quota" before fetching a new ticket: check its logged PR state (if merged, verify
   and do "One ticket" step 6; if closed without merging, park the ticket in Needs you with the PR
   URL instead of resuming or pushing; otherwise reuse its logged worktree path when it still
   exists, or start a new worktree at its logged branch sha if gone, and continue from its logged
   step with local uncommitted or reserved edits in place).
6. **Next ticket.** When no ticket is in progress, fetch the next one in the kickoff's scope as
   the tracker doc says, skipping tickets this loop parked, failed or skipped. The loop ships
   only this ticket. When the Goal names tickets and the fetched ticket is not one of them, start
   nothing: if the Needs you queue does not have it yet, add a line that names the fetched ticket,
   its ticket cost and the next Goal ticket, where "yes <ticket>" adds the fetched ticket to the
   Goal and "no <ticket>" adds its row with the State `skipped`, thus this loop skips it also
   after a restart. Remove that line when the fetch gives a Goal ticket again. When the Goal is
   "as many tickets as the limits allow", get the ticket cost of the fetched ticket as "Start"
   step 3 says. When you start the ticket, add its row. The writer claims it. Work on one ticket
   at a time unless the kickoff allows more.
7. **Report.** Update the log status, the session title if the harness has one, and send one
   notification for each merge, park, fail and stop.

## One ticket

Give the ticket to one writer agent, with a worktree of its own (reuse the logged worktree path
when resuming a quota-stopped ticket whose worktree still exists; otherwise a harness-isolated
worktree whose working directory is that worktree when available), and the brief from
[BRIEF.md](BRIEF.md), filled from the repo profile and the kickoff. The writer runs every step
below, starts its own reviewers, and reports in 8 lines or less. You keep the log, the
Needs you queue and the order of merges.

Start each writer with the agent type `loop-writer` when the harness lists it (Claude Code, after
`user/install`), because it asks for a 1-hour prompt cache, which survives most waits for
reviewers; else with the repo profile's agent type for code work.

Fill the brief again for each writer. Copy the "Rules" section of the brief word for word. You can
add a rule after the rules, but keep each rule as the brief gives it.

When the loop's repo holds the `agent-loop` skill, before each writer, run `git fetch` and make a
new worktree of your own at `origin/<default branch>`, detached. Fill the brief from the `BRIEF.md`
of that worktree, and start the writer immediately. In the "Steps" of the brief, give the path of
the folder of skills in that worktree. The writer reads and follows each skill there as a file,
because the installed copies can come from a checkout on a different branch. Remove that worktree
with the other worktrees of the ticket.

1. **Spec:** when the ticket changes what users see and has no description of what the user sees,
   a reader writes it from the repo's UX rules. The rules win over the ticket text, and the reader
   corrects each ticket line that the description overrides.
2. **Implement:** the writer runs `frontier` on the ticket through its Close step (claim, build,
   the review loop, the PRs sized for agent review, close), plus the area's extra checks. Returns
   `gate-edit` with the tip sha and the exact diff, or `red`.
3. **Gate check:** the diff of the top head against the default branch touches no gate file, and
   adds no dependency, except edits the kickoff approved. Again before each merge, as its own step.
4. **UX review:** when the diff changes what users see, a reader drives the built app and reviews
   it. The writer fixes every finding, and `frontier` step 5 reviews these commits.
5. **Merge:** as `frontier` step 8 says, when its review loop is done, the check is green, the gate
   check passes and all CI checks pass. When the CI checks do not start, the writer returns `ready`.
   Under the kickoff's grant to merge without CI, run the grant's checks yourself, in a detached
   worktree of your own after the setup command, then merge that head as "Park" says for a merge.
   Without the grant, park the ticket for the owner's yes.
6. **After the merge:** the ticket is closed, `prune-merged` ran, the ticket's worktrees are gone,
   and a reader did the follow-ups of `BRIEF.md` step 5 for the Minor findings that the review
   left open, given that step's sentences from "Then have a reader" word for word.

**Verify** each report before you log it: a report is a claim, not proof. For `merged`, check that
the ticket is closed, each PR is merged, and the default branch's tree equals the tree of the
reviewed top head merged onto the base. Remove leftover clean, pushed worktrees of the ticket's
agents.

**Decide** each routine question yourself: scope, size, wording, order, a follow-up split, a code
design choice, a UX detail that the rules leave open. Record each one, also one that is clear to a
reviewer. Write a decision about the diff and its sources as a decision line of the PR body
(`pull-request` step 4). Write a decision about the ticket set, such as the order or a follow-up
split, on the ticket. When no PR holds the work, write each decision on the ticket. Before you
park for a question, read all the ticket's comments: the owner's answer is often there.

**Park** a ticket only for a reserved item or a refusal. Do not park for a refusal that tells you to
split a call.
The agent that needs a reserved change commits the rest, does not push, removes the reserved diff
from its working tree, and returns its branch, the tip sha and the exact diff. A writer whose merge
needs a merge without CI or another reserved item returns `ready` with the head sha.
The Needs you line holds the ticket, the PR, the head sha, one question in plain words, what
"yes <ticket>" does, and the diff.
When the owner answers "yes <ticket>", do the approved action yourself, because a writer does not
take an approval that another agent passes on:

- **Reserved change:** add a worktree of your own at the tip sha, detached, and run the setup
  command there. Run `git apply --index` with the approved diff, commit as the `commit` skill says,
  run the check command, and push with `git push origin HEAD:refs/heads/<branch>`. The push also
  carries the writer's commits that use the change, so the pre-push gate passes. If the check is
  red or the push is refused, park the ticket with the output. Remove your worktree. Then tell the
  writer to continue from the pushed sha, with the owner's answer and its Needs you line word for
  word. If it cannot get a message, remove its worktree, which is now clean and pushed, and start a
  new writer with the Start point "the approved branch <branch> at <pushed sha>".
- **Merge:** merge the approved head as `frontier` steps 8.3 and 8.4 say, then do step 6 with readers. No
  writer continues the ticket. If the default branch moved, remove the writer's worktree and start a
  new writer that resumes <branch> at <head> at `frontier` step 8. A yes covers
  only the head that it names, so the new head needs a new yes unless a grant covers it.

A merge under the kickoff's grant to merge without CI is a normal merge only. That grant is not the
owner's word for an admin merge or for a change to required checks, which `pull-request` names for
checks that never start. When the merge command stops for any reason, park the ticket with its
output.

**Fail** a ticket after the last review round of `frontier` leaves a Critical or Important finding
open, two time-outs, or a red check that two fix attempts did not cure. For open findings, the log
gives the owner each one with the fix that the writer recommends.

**Resume** a writer that stopped on a network or API error: send it a message so it keeps its
context, and tell it to read the real branch and PR state first. That stop is not a time-out. A
writer that runs more than 4 hours since its last start: stop it, remove its worktree, start it
once more.

## Quota

The percent is the highest weekly usage the harness reports. The **ticket cost** of a ticket comes
from "Start" step 3. With the kickoff's limits `start` and `park`:

- Start no ticket when the percent is at `start` or more, or the percent plus 1.5 × the ticket's
  cost is more than `start`.
- At `park` or more, or when the owner asks to pause for quota, stop active writers and cancel
  pending wake timers. For each clean branch that holds no reserved edits, read any PR on it
  first (`gh api repos/{owner}/{repo}/pulls/<n> -q .state` prints `open`, or
  `glab mr view <iid> -F json --jq .state` prints `opened`), and push only when no PR exists yet
  or its PR is still open, through the normal pre-push check (if a check rejects a branch, leave it
  local and record the output; skip no hook). Leave uncommitted or reserved edits local in the
  worktree, remove clean detached review worktrees, write each branch, branch sha, PR URL,
  worktree path, step and last review (head, round, open findings) into the log (keeping the ticket
  in progress for resume), and set the log status to stopped.
- A ticket that the owner names as small may start beside this rule, as the owner says. When the
  rule stops the loop, name the next ticket and its ticket cost in the stop message, so the
  owner can allow a small one.
- When another usage window is at the kickoff's `start` limit or more, start no agent; wake again
  one hour later.

## Stop

Stop when the quota rule stops new tickets and none is in progress; when the kickoff's deadline
passed; when the Goal names tickets, none is in progress, no Needs you line names a Goal ticket,
and the fetch gives no ticket or no open Goal ticket is a candidate ("Start" step 3); when no
ticket is startable, none is in progress and the Needs you queue waited 24 hours; or after 3
failed tickets in a row. On stop: write the log status as stopped with the reason and one table
(done, open, what each open item needs from the owner), notify, and schedule no next wake. Then
close the log issue only when all three hold: no ticket is in progress (a ticket paused for quota
is still in progress), the stop table has no open item, and the Needs you queue is empty
("None." as [LOG.md](LOG.md) writes it, or "None"). Close it with the Close log row of
[TRACKERS.md](TRACKERS.md). Done when the log holds the final status, the reason and
the table, the owner is notified, no next wake is scheduled, and the log is closed only when
those three conditions hold.

## Retro

After 4 and after 8 merged tickets, a reader follows steps 1 to 3 of the installed `SKILL.md` of
`retro-lean` to list the costs and keep at most 2 fixes. As the argument of step 1, give the reader
the transcript file of each coordinator session from the loop data and the time of the last retro,
or of the loop start; the reader reads only the entries after that time, in these files and in
those of their subagents. Each fix becomes a ready ticket, or a Needs you line when it needs a
reserved change. Write the time of the retro and the counts into the loop data's retro lines.

## Harness fallbacks

| Missing | Fallback |
|---|---|
| A way to wake later | Run the cycles in one session, and wait on each writer's result |
| A usage reading | Count tickets (stop after the kickoff limit), and fill each writer brief's no-usage-reading placeholder in `BRIEF.md` step 1 |
| Subagents | Start no loop, because each merge needs an independent Reviewer. Tell the owner |
| A worktree for each subagent | Run one writer at a time, in one worktree; reviewers read only |
| Subagents that start subagents | Each writer returns `review` with its branch and head sha before each round of `frontier` step 5. You start the Reviewers and send their findings to the writer, which fixes them and goes on. You also start each reader of the brief, when the writer returns for it; a writer names the work it did without subagents in its report, never in a PR body or commit |
| Notifications | The log status is the only report |

## Rules

- Each time comes from `date -u`.
- One check run at a time on the machine; when the machine's load is high (for example a load
  average over 20), wait 5 minutes before the next one.
- Read only what decides the next step: `--jq`, `| tail`. Save each check's full output to a file and
  read its end, so a failure stays readable. Ask each agent for 10 lines or less.
- Read a ticket's body and each comment in full, never cut short: a later comment can replace
  the brief.
- Agents write files with their file tool, in a `mktemp -d` folder. They run `git`, host CLI,
  check and cleanup commands by the command rule of `BRIEF.md` "Rules".
- If the harness tells an agent to split a refused call, the agent splits it and runs the parts.
  After a different refusal, park the ticket with the command and the cause. Run the command no
  other way.
- Remove a worktree only when it is clean, its commits are pushed and no agent works in it.
  Delete a branch only after its push succeeded or its PR merged.
- After the kickoff is agreed, never wait for the owner in chat: park and continue with the next
  ticket.
