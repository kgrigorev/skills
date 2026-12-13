---
name: ticket-fit
description: List the tickets that are ready now, smallest first, with a model, an effort and a measured cost for each.
argument-hint: "[ticket set] [percent used, such as 40%]"
disable-model-invocation: true
---

# Ticket fit

When the owner has little quota or time left, list every ticket that an agent can ship now,
smallest first. Give each one a model, an effort and the cost that earlier runs measured,
and the command that starts it. The owner decides what to spend. This skill only reads:
`frontier` claims and builds the ticket that the owner selects.

`$ARGUMENTS` can give one ticket set (a `.scratch` folder, a label or a map issue, as the repo's
tracker doc defines it), the percent used, or both. The percent ends in `%`, such as `40%`. With
no ticket set, use each ticket set of each repo in this session.

## Steps

1. **Usage.** Read the percent of each weekly window of the plan, and the reset time. In the
   Claude desktop app, `get_usage` gives them. In a cloud session, `get_session` gives the reset
   time (`resetsAt`) and no percent. The all-models window limits each model. Without a reading,
   use the percent of the argument as the highest window, or ask the owner for the percent.
   Ask the owner for the reset time and the session effort (step 5) when no tool gives them.
   Done when you have the percent used in each window or the highest one, the reset time and the
   session effort.
2. **Repo.** Read `AGENTS.md` or `CLAUDE.md`, and record these items:
   - the tracker doc, and whether it says how to fetch, claim and close a ticket, as `frontier`
     needs
   - the triage doc, which gives the ready role and the rules that a ready ticket must obey
   - the gate files, as `AGENTS.md` or the files it points to name them
   - the check command, and what it must have to run (for example Docker or a browser)

   A ticket that changes another repo also takes that repo's gate files, check command and open
   PRs. Done when each item has a value or "none".
3. **Candidates.** For each ticket set, list each **ready ticket**: it has the ready role of the
   triage doc, no open blocker and no claim, as the tracker doc defines these. Read blockers from
   each place that the tracker doc names, the code host's issue dependencies included. When the
   doc or `AGENTS.md` names a command that lists the unblocked ready tickets, use it. A set whose
   tracker doc does not say how to fetch, claim and close has no candidates, because `frontier`
   stops there. Done when each ticket set has its list of ready tickets, or the reason it has
   none.
4. **Read.** For each candidate, read the full ticket with its comments and the files that it
   names. Remove it, and keep the reason, when:
   - it breaks a rule of the triage doc (record the result of each rule)
   - it has open sub-issues, thus it is a spec and not one ticket
   - its work is already on the default branch (the report then says to close it)
   - a running agent loop (step 7) names it in its Goal

   Estimate the changed lines from the files and the criteria. The **size** is small up to 50
   lines, medium up to 300, and large above 300. Find the open PRs and the running agent loops
   that change the same files. Done when each candidate has the result of each triage rule, its
   files, its size and the overlapping work.
5. **Model.** Give each candidate a model and an effort from this table. The first row that
   agrees with the ticket applies. The session model is the model that you use for design, and
   the session effort is the effort that you run at (`effort_level` of `get_session` in a cloud
   session, or else the owner's answer of step 1).
   Shared code is code that another project or package of the repo imports.

   | The ticket | Model | Effort |
   |---|---|---|
   | Has a design choice open, or changes shared code, a gate file, or skill or prompt text | Session model | Session effort |
   | Has a result that the check command examines fully (a docs line, a flag, a message with its test) | Sonnet | Low |
   | Changes code with tests in one area, and states each criterion | Sonnet | Session effort |
   | Any other ticket | Session model | Session effort |

   Done when each candidate has a model, an effort and the reason.
6. **Cost.** Measure what merged tickets cost, by size. The usage window covers every repo, thus
   read the three newest agent loop logs ([LOG.md](../agent-loop/LOG.md)) by creation date of each
   repo in this session, open and closed, that have a ticket row with a range. Use each ticket
   row whose range is in one weekly window, shared rows included. Take the cost of a size from
   measured tickets only. [LOG.md](../agent-loop/LOG.md) defines a range in one weekly window and
   a measured ticket under the Tickets table:
   - **Share:** cut the percent axis of the log at each claim and each end. Divide each segment
     evenly between the rows whose range covers it, and add up the parts of each row. A merged
     ticket's share also holds the shares of its earlier failed rows.
   - **Size:** the changed lines of the ticket's merged PRs, added up:
     `gh api repos/<owner>/<repo>/pulls/<n> --jq '.additions + .deletions'`.

   The cost of a size is the median share of the measured tickets of that size, and its range is
   the lowest and the highest share. The logs do not record the model, so the range is for the
   session model; Sonnet costs less, by an amount that no log measures. A size with fewer than 3
   measured tickets of its own takes the median and range of the nearest larger size with 3 or
   more, marked "from <size>", with both ticket counts. With no such size, it uses its own
   tickets, marked "thin", or "no measurement" when it has none. Done when each size has a
   median, a range and its ticket count, or "no measurement".
7. **Room.** A running loop is an open log of a repo in this session whose state is not stopped.
   For each one, reserve the cost still ahead of its Goal: the Goal of its kickoff and each later
   owner change in its loop data, with the ticket cost recorded there. A Goal ticket that has not
   started reserves its cost; one in progress reserves its cost minus the percent spent since its
   claim, at least 0. A Goal of "as many tickets as the limits allow" reserves the loop's `start`
   limit minus the percent now, at least 0. The room is 100 % minus the highest percent of step 1,
   minus each reserve. Done when the room and each reserve have a value.
8. **Report.** Send this, in this order:
   1. One room line: the percent used in each window, each reserve with its loop, the room and
      the reset time.
   2. A table, smallest first, of at most 12 rows, then one line "+N more" with their sizes:
      ticket, size, files, model and effort, median cost with its range, ticket count and mark
      ("from <size>" or "thin"), the running total of the medians over the rows that change no
      file of open work, and what the work needs (what the check command must have to run, and
      the open PRs and loops that change the same files).
   3. One line for each removed ticket and for each set with no ready ticket, with its reason.
   4. The next command for each ticket in table order while the running total of medians stays
      within the room: `/model <model>` and `/effort <level>`, with the level written out, then
      `/frontier <ticket>`. The model is `sonnet` for Sonnet, and the model ID in your context for
      the session model. On the owner's machine, the typed commands save each value as the
      default for new sessions; to change only this session, the owner selects the model and the
      level in the `/model` picker and presses `s`.
      Mark each ticket whose range top is more than the room as "can cost more than the room".
      When the first ticket's median is already more than the room, write "No ticket fits" and
      the reset time.

   Done when the owner has the report, and the skill changed no file and no ticket.
