---
name: ticket-fit
description: Compare the frontier tickets with the quota that is left, and give a model and an effort for each.
argument-hint: "[ticket set]"
disable-model-invocation: true
---

# Ticket fit

Find the frontier tickets that a smaller model can ship on the quota that is left. Give the owner
one table and the next command. This skill only reads: `frontier` claims and builds the ticket
that the owner selects.

`$ARGUMENTS` is one ticket set (a `.scratch` folder, a label or a map issue, as the repo's tracker
doc defines it). With no argument, use each ticket set of the repo.

## Steps

1. **Usage.** Read the percent of each weekly window of the plan, and the reset time. In the
   Claude desktop app, `get_usage` gives them. The all-models window limits each model. Without a
   reading, ask the owner for the percent. Done when the reply gives the percent left in each
   window and the reset time.
2. **Repo.** Read `AGENTS.md` or `CLAUDE.md`, and record these items:
   - the tracker doc
   - the triage doc, which gives the rules that a ready ticket must obey
   - the check command, and what it must have to run (for example Docker or a browser)

   Without a tracker doc, stop and tell the owner that `frontier` needs one. When the owner chose
   a tracker of [the agent-loop trackers](../agent-loop/TRACKERS.md), use its "Find ready
   tickets" row instead. Done when the tracker doc has a value or the owner knows that it is
   missing, and each other item has a value or "none".
3. **Candidates.** For each ticket set, get the frontier ticket as the tracker doc says. When the
   doc or `AGENTS.md` names a command that lists the ticket sets or their frontier tickets, use
   that command. When the doc gives no order for a set, the ready, unblocked and unclaimed ticket
   with the lowest number is its frontier ticket. `frontier` ships only the frontier ticket of a
   set, thus the candidates are these tickets. Done when each ticket set has one frontier ticket,
   or the reason it has none.
4. **Read.** For each candidate, read the full ticket with its comments and the files that it
   names. Read its blockers from each place that the tracker doc names, the code host's issue
   dependencies included. Apply each rule of the triage doc to the ticket, and record the result
   of each rule. Remove a candidate that has an open blocker or breaks a rule of the triage doc,
   and keep the reason. Find the open PRs and the running agent loops that change the same files.
   Done when each candidate has its blocker state, the result of each triage rule, the files that
   it changes and the overlapping work.
5. **Size.** Give each candidate a model and an effort from this table. The first row that agrees
   with the ticket applies. The session model is the model that you use for design.

   | The ticket | Model | Effort |
   |---|---|---|
   | Has a design choice open, or changes shared code, a gate file, or skill or prompt text | Session model | Default |
   | Has a result that the check command examines fully (a docs line, a flag, a message with its test) | Sonnet | Low |
   | Changes code with tests in one area, and states each criterion | Sonnet | Default |
   | Any other ticket | Session model | Default |

   Done when each candidate has a model, an effort and the reason.
6. **Fit.** Give each candidate its ticket cost, as the "Ticket cost" item of agent-loop
   [Start](../agent-loop/SKILL.md#start) step 3 says. Take the `start` limit from the kickoff of
   the agent loop that runs in the repo, else the limit is 100 %. A ticket fits when the highest
   percent used plus 1.5 × its cost is at most the limit, as the
   [quota rule](../agent-loop/SKILL.md#quota) says. That cost is for the session model. For
   Sonnet, no measurement exists: write "not measured", and let the owner decide. Done when each candidate has "fits", "does not fit" or "not measured".
7. **Report.** Send this, in this order:
   1. The ticket to start, or "No ticket fits" with the reset time.
   2. One quota line: the percent left in each window, the reset time and the ticket cost used.
   3. A table: ticket, work, files, model and effort, fit. Smallest first. The work names what
      the check command must have to run, and the open PRs and loops that change the same files.
   4. One line for each removed ticket, with its reason, and one line that names each set where
      you used the lowest number because the tracker doc gives no order.
   5. The next command: the model and effort to select in the harness, then `/frontier <ticket>`.

   Done when the owner has the report, and the skill changed no file and no ticket.
