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
   reading, ask the owner for the percent. Done when the reply gives the percent used in each
   window and the reset time.
2. **Repo.** Read `AGENTS.md` or `CLAUDE.md`, and record these items:
   - the tracker doc
   - the triage doc, which gives the rules that a ready ticket must obey
   - the check command, and what it must have to run (for example Docker or a browser)

   Without a tracker doc, stop and tell the owner that `frontier` needs one. Done when the tracker
   doc has a value and each other item has a value or "none".
3. **Candidates.** For each ticket set, get the frontier ticket as the tracker doc says. When the
   doc or `AGENTS.md` names a command that lists the ticket sets or their frontier tickets, use
   that command. When the doc gives no order for a set, the set has no frontier ticket, with the
   reason "the tracker doc gives no order". `frontier` ships only the frontier ticket of a set,
   thus the candidates are these tickets. Done when each ticket set has one frontier ticket, or
   the reason it has none.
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
6. **Fit.** Get the ticket cost of each candidate and the room, as the "Ticket cost" and "Room"
   items of agent-loop [Start](../agent-loop/SKILL.md#start) step 3 say. The percent now is the
   highest percent of step 1, as the [quota rule](../agent-loop/SKILL.md#quota) says. For `start`,
   find each open log of the repo ([LOG.md](../agent-loop/LOG.md)) with a state other than stopped.
   Read the kickoff and each later owner change to it in the loop data comment of each log, and use
   the lowest `start` limit. Without such a log, use 100 %. A ticket fits when 1.5 × its cost is at
   most the room. That cost is for the session model. For Sonnet, no measurement exists: write "not
   measured", and let the owner decide. Done when each candidate has "fits", "does not fit" or "not
   measured".
7. **Report.** Send this, in this order:
   1. The ticket to start. Do not select a ticket that changes a file that an open PR or a
      running agent loop also changes. Without a ticket to start, write "No ticket to start" and
      each cause that applies: tickets that do not fit (give the reset time), tickets that fit but
      change the same files as open work (name the PRs and loops), or "not measured" tickets that
      the owner must decide on (name them).
   2. One quota line: the percent used in each window, the limit, the room and the reset time.
   3. A table: ticket, work, files, model and effort, ticket cost and fit. Smallest first. The
      work names what the check command must have to run, and the open PRs and loops that change
      the same files.
   4. One line for each removed ticket and for each set with no frontier ticket, with its reason.
   5. The next command: the model and effort to select in the harness, then `/frontier <ticket>`.

   Done when the owner has the report, and the skill changed no file and no ticket.
