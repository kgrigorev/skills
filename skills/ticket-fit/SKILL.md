---
name: ticket-fit
description: List the tickets that are ready now, smallest first, with a model, an effort and a measured cost range for each.
argument-hint: "[ticket set]"
disable-model-invocation: true
---

# Ticket fit

When the owner has little quota or time left, list every ticket that an agent can ship now,
smallest first. Give each one a model, an effort and the cost range that earlier runs measured,
and the command that starts it. The owner decides what to spend. This skill only reads:
`frontier` claims and builds the ticket that the owner selects.

`$ARGUMENTS` is one ticket set (a `.scratch` folder, a label or a map issue, as the repo's tracker
doc defines it). With no argument, use each ticket set of the repo.

## Steps

1. **Usage.** Read the percent of each weekly window of the plan, and the reset time. In the
   Claude desktop app, `get_usage` gives them. The all-models window limits each model. Without a
   reading, ask the owner for the percent. Done when the reply gives the percent used in each
   window and the reset time.
2. **Repo.** Read `AGENTS.md` or `CLAUDE.md`, and record these items:
   - the tracker doc
   - the triage doc, which gives the ready role and the rules that a ready ticket must obey
   - the check command, and what it must have to run (for example Docker or a browser)

   Without a tracker doc, stop and tell the owner that `frontier` needs one. Done when the tracker
   doc has a value and each other item has a value or "none".
3. **Candidates.** For each ticket set, list each **ready** ticket: it has the ready role of the
   triage doc, no open blocker and is not taken, as the tracker doc's fetch defines these three.
   Read blockers from each place that the tracker doc names, the code host's issue dependencies
   included. When the doc or `AGENTS.md` names a command that lists the unblocked ready tickets,
   use it. Done when each ticket set has its list of ready tickets, or "none".
4. **Read.** For each candidate, read the full ticket with its comments and the files that it
   names. Apply each rule of the triage doc, and record the result of each rule. Remove a
   candidate that breaks a rule, and keep the reason. Find the open PRs and the running agent
   loops that change the same files. Done when each candidate has the result of each triage rule,
   the files that it changes, its changed lines as an estimate, and the overlapping work.
5. **Model.** Give each candidate a model and an effort from this table. The first row that
   agrees with the ticket applies. The session model is the model that you use for design.

   | The ticket | Model | Effort |
   |---|---|---|
   | Has a design choice open, or changes shared code, a gate file, or skill or prompt text | Session model | Default |
   | Has a result that the check command examines fully (a docs line, a flag, a message with its test) | Sonnet | Low |
   | Changes code with tests in one area, and states each criterion | Sonnet | Default |
   | Any other ticket | Session model | Default |

   Done when each candidate has a model, an effort and the reason.
6. **Cost.** Measure what merged tickets cost, by size. Read the three newest agent loop logs
   ([LOG.md](../agent-loop/LOG.md)) of each repo in this session, open and closed. For each merged
   ticket whose "% at claim" and "% at end" are in one weekly window (an end below the claim shows
   a reset):
   - **Share:** "% at end" minus "% at claim", divided by the number of tickets of its log whose
     ranges overlap its range, itself included. Two ranges that share only an end point do not
     overlap.
   - **Size:** the changed lines of its merged PRs:
     `gh api repos/<owner>/<repo>/pulls/<n> --jq '.additions + .deletions'`, added up. Small is
     at most 50 lines, medium at most 300, large more than 300.

   The cost range of a size is the lowest and the highest share of that size. Give each candidate
   the range of its size, from step 4's estimate. The logs do not record the model, so the range
   is for the session model; Sonnet costs less, by an amount that no log measures. Done when each
   size has a range and its ticket count, or "no measurement".
7. **Room.** The room is 100 % minus the highest percent of step 1, minus the cost still ahead
   for each running loop: an open log of a repo in this session whose state is not stopped, and
   the ticket costs of the Goal tickets in its kickoff that have not merged. A candidate **fits**
   when the top of its range is at most the room, **may fit** when only the bottom is, and does
   not fit otherwise. Done when each candidate has "fits", "may fit", "does not fit" or "no
   measurement".
8. **Report.** Send this, in this order:
   1. One room line: the percent used in each window, the cost reserved for running loops, the
      room and the reset time.
   2. A table: ticket, size and changed lines, files, model and effort, cost range and fit, and
      what the work needs: what the check command must have to run, and the open PRs and loops
      that change the same files. Smallest first.
   3. One line for each removed ticket and for each set with no ready ticket, with its reason.
   4. The next command for each ticket that fits or may fit and changes no file of open work, in
      table order: the model and effort to select in the harness, then `/frontier <ticket>`.
      Without such a ticket, write "No ticket fits" and the reset time.

   Done when the owner has the report, and the skill changed no file and no ticket.
