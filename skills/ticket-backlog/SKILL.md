---
name: ticket-backlog
description: Triage every open ticket of a repo in one run, merge the tickets that one change fixes, close what is not worth its cost, and apply the result after one yes from the owner. Use when the owner asks to triage or work down the open tickets or issues of a repo. Skip for open PRs.
argument-hint: "[repo or ticket set]"
---

# Ticket backlog

A **ticket backlog** run takes every open ticket of the repo's tracker, or of the ticket set the
owner names, to a final state in one pass. It checks each ticket against the code and the
history, merges the tickets that one change would fix, and closes the tickets that cost more than
they give. The owner says yes once, to the whole result.

This skill uses Matt Pocock's `triage` skill for the roles, the outcomes, the agent brief and the
record of rejected requests. `triage` sets `disable-model-invocation`, so read its installed
files: `SKILL.md`, `AGENT-BRIEF.md` and `OUT-OF-SCOPE.md`. The repo's tracker doc and its
triage-labels doc, which `AGENTS.md` names, give the commands, the role strings, and how a comment
and a close look. In a harness that refuses GitHub GraphQL, use the REST form of each command. If
the repo lacks these docs or `triage` is not installed, stop and name what is missing.

Steps 1 to 6 only read. Write to the tracker only in step 7, after the owner's yes.

## Steps

1. **Snapshot.** Save each open ticket with all its comments to a scratch folder, one file per
   ticket. Set aside each ticket that is claimed or that an open PR changes: the run leaves it
   alone and step 6 lists it. Read the repo's `.out-of-scope/` folder if it has one. List the
   commits of the default branch since the oldest open ticket. Take the count of open tickets
   from a query other than the list, such as the `total_count` of GitHub's issue search, and
   list with a limit above that count. Done when the number of files equals that count.
2. **Cluster.** Group the tickets by the file, prompt or module that their fix would edit. Done
   when each ticket is in one cluster, with at most 10 tickets in a cluster.
3. **Analyse.** Start one reader subagent per cluster. The reader reads its tickets in full and
   the code they cite on the default branch, runs a bug's reproduction where it can, and returns
   for each ticket: the status, the evidence (a file and line, a commit, a command and its
   output), the duplicates, the `.out-of-scope/` match, the verdict of [Verdicts](#verdicts), and
   a brief as `AGENT-BRIEF.md` says for a ticket that stays open. Done when each ticket has these
   fields.
4. **Refute.** Start one skeptic subagent per cluster, not the reader of that cluster. It tries to
   refute each verdict against the files and the history, and returns agree or a correction with
   its evidence. Without subagents, do steps 3 and 4 yourself and mark each verdict unrefuted in
   step 6. Done when each verdict has a skeptic answer or that mark.
5. **Consolidate.** With all verdicts and skeptic answers, decide each disagreement by reading the
   code yourself. Then find the duplicates across clusters and form the groups of
   [Groups](#groups). A gap that no open ticket covers gets a new ticket. Done when each ticket
   has one final state, and each group has a lead and a landing order.
6. **Owner gate.** Send the owner a table with one row per ticket that is not set aside (ticket,
   current state, final state, one-line reason), the groups, the set-aside tickets, and the open
   decisions: each `.out-of-scope/` match, and each decision that no file, run or history
   settles. The current state is the ticket's state role in the snapshot, or none. Where a ticket
   has more than one state role in the snapshot, list the roles as its current state, flag the
   ticket as a conflict in the open decisions, and give the final state that you recommend. The
   final state is a state role or a close form. A row whose two states differ is a state change.
   For each decision, give what each choice changes, its cost and risk, and your recommendation.
   Done when each ticket that is not set aside, new tickets included, has a row with both states,
   each ticket with more than one state role is an open decision, no final state is
   `needs-triage`, and the owner says yes to the table with their changes in it.
7. **Apply.** Write the exact action for each ticket: roles, new title, blockers, comment, close
   form. Set each landing order as a blocker, in the form that the tracker doc gives: the later
   ticket is blocked by the earlier one. Set a blocker only where the order matters. When either
   ticket can land first and the second only adjusts a line, say so in the brief of the later
   ticket and set no blocker. Have a second agent check the actions against the final states and
   the files, and correct them.
   Open one PR that adds each rejected enhancement to `.out-of-scope/` as `OUT-OF-SCOPE.md` says,
   so that the close comments can link its files. Then apply the actions in this order: new
   tickets, so that comments can cite their ids; each group lead; the other tickets. Where the
   tickets are files, the actions are commits, landed as the tracker doc says. Read the result
   back. Done when the read-back matches the actions, each open ticket that the run did not set
   aside has one state role and, where the tracker has category roles, one category role, and
   each landing order that matters is a blocker.

## Verdicts

The status of a ticket is one of: **fixed** (name the commit, or the file and line), **obsolete**
(the rule or the text it rests on is gone), **invalid** (the claim is false on the default
branch), **duplicate**, or **valid**. Close a fixed or obsolete ticket as `triage` closes an
already implemented one, and an invalid one as a rejected bug.

Keep a valid ticket open, `ready-for-agent` or `ready-for-human`, when both are true:

- A run, a user or a test met the problem, or the current files confirm the claim.
- The fix gives more than it costs. Text that every run of a skill or prompt reads is a cost on
  every run.

Close a valid ticket as not worth it when one of these is true:

- No run has met the case, and a rule or a limit that exists already bounds it.
- It asks for speed and gives no measurement.
- Its only ground is a rule that the repo dropped.

The close comment gives the reason and the evidence that would reopen the ticket. A ticket that
lacks the facts to judge goes to `needs-info` as `triage` says. For any other valid ticket, weigh
its gain against its cost yourself, with the evidence you have. Only a choice between two designs
that both work goes to the owner.

## Groups

Tickets whose fixes edit the same section, prompt or function form one group, also when their
titles differ. The **lead** is the ticket whose body is still true on the default branch and whose
scope the merged fix takes; when no member's body is still true, a new ticket is the lead. The
lead gets a title for the whole change and one brief that covers every member. Each other member
closes as a duplicate of the lead, with a one-line comment that names it. Move the blockers, the
child links and the cited specs of a closed member to the lead. A ticket that two groups cover
closes as a duplicate of both leads. When two groups edit the same text, the groups give the
order in which they land, and step 7 sets it as a blocker between the two leads where the order
matters.

## Tracker text

Leave out the `triage` disclaimer where the owner's writing rules forbid AI attribution.
