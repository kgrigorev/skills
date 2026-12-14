---
name: ticket-backlog
description: Triage the backlog of open tickets in one run, merge the tickets that one change fixes, close what is not worth its cost, and apply the result after one yes from the owner. Use when the owner asks to triage, clean up or work down the open tickets or issues of a repo. Skip for open PRs.
argument-hint: "[repo or ticket set]"
---

# Ticket backlog

A **ticket backlog** run takes every open ticket of the repo's tracker to a final state in one
pass. It checks each ticket against the code and the history, merges the tickets that one change
would fix, and closes the tickets that cost more than they give. The owner says yes once, to the
whole result.

This skill uses Matt Pocock's `triage` skill for the roles, the agent brief and the record of
rejected requests. `triage` sets `disable-model-invocation`, so read its installed files:
`SKILL.md` (roles and outcomes), `AGENT-BRIEF.md` and `OUT-OF-SCOPE.md`. The repo's tracker doc,
which `AGENTS.md` names, gives the commands, the label or status strings, and how a comment and a
close look. In a harness that refuses GitHub GraphQL, use the REST form of each command. If the
repo lacks the tracker doc or `triage` is not installed, stop and name what is missing.

Steps 1 to 6 only read. Write to the tracker only in step 7, after the owner's yes.

## Steps

1. **Snapshot.** Save each open ticket with all its comments to a scratch folder, one file per
   ticket. Read the repo's `.out-of-scope/` folder if it has one. List the commits of the default
   branch since the oldest open ticket. Done when every open ticket has a file.
2. **Cluster.** Group the tickets by the file, prompt or module that their fix would edit. Done
   when each ticket is in one cluster, with at most about 10 tickets in a cluster.
3. **Analyse.** Start one reader subagent per cluster; without subagents, do the clusters one at a
   time. The reader reads its tickets in full and the code they cite on the default branch, runs a
   bug's reproduction where it can, and returns for each ticket: the status, the evidence (a file
   and line, a commit, a command and its output), the duplicates, the verdict of
   [Verdicts](#verdicts), and a brief as `AGENT-BRIEF.md` says for a ticket that stays open. Done
   when each ticket has these fields.
4. **Refute.** Start one skeptic per cluster, not the reader of that cluster. It tries to refute
   each verdict against the files and the history, and returns agree or a correction with its
   evidence. Done when each verdict has a skeptic answer. A ticket without one stays
   `needs-triage`.
5. **Consolidate.** With all verdicts and skeptic answers, settle each disagreement by reading the
   code yourself. Then find the duplicates across clusters and form the groups of
   [Groups](#groups). Done when each ticket has one final state, and each group has a lead and a
   landing order.
6. **Owner gate.** Send the owner one table (ticket, final state, one-line reason), the groups,
   and the open decisions. A decision goes to the owner only when no file, run or history settles
   it. For each, give what each choice changes, its cost and risk, and your recommendation. Done
   when the owner answers.
7. **Apply.** Write the exact action for each ticket: roles, new title, comment, close reason.
   Have a second agent check the actions against the final states and the files, and correct
   them. Then apply them in this order: new tickets, so that comments can cite their ids; each
   group lead; the other tickets. Where the tickets are files, the actions are commits, landed as
   the tracker doc says. Read the result back. Done when each open ticket has exactly one category
   role and one state role, and the read-back matches the actions.
8. **Record.** Add each rejected enhancement to `.out-of-scope/` as `OUT-OF-SCOPE.md` says, in one
   PR, and link the file from the ticket's close comment. Done when the PR is open.

## Verdicts

The status of a ticket is one of: **fixed** (name the commit), **obsolete** (the rule or the text
it rests on is gone), **invalid** (the claim is false on the default branch), **duplicate**, or
**valid**.

Keep a valid ticket open, `ready-for-agent` or `ready-for-human`, when both are true:

- A run, a user or a test met the problem, or the current files confirm the claim.
- The fix gives more than it costs. Text that every run of a skill or prompt reads is a cost on
  every run.

Close a valid ticket as not worth it when one of these is true:

- No run has met the case, and a rule or a limit that exists already bounds it.
- It asks for speed and gives no measurement.
- Its only ground is a rule that the repo dropped.

The close comment gives the reason and the evidence that would reopen the ticket.

## Groups

Tickets whose fixes edit the same section, prompt or function form one group, also when their
titles differ. The **lead** is the ticket whose body is still true on the default branch and whose
scope the merged fix takes. It gets a title for the whole change and one brief that covers every
member. Each other member closes as a duplicate of the lead, with a one-line comment that names
it. A ticket that two groups cover closes as a duplicate of both leads. When two groups edit the
same text, the table gives the order in which they land.

## Tracker text

Write each comment, brief and title by the owner's writing rules. Those rules win over the
`triage` disclaimer: where they forbid AI attribution, leave the disclaimer out.
