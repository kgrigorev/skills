# Payoff brief

Fill each `<...>` slot. The text between the lines is the body of the payoff ticket. The session
that the owner starts for it reads only that text.

---

# Payoff check of the <ticket set> rush (<payoff ticket id>)

A rush built the ticket set `<ticket set>` as throwaway code. Its analysis corrected the plan
before the careful build: `<path of analysis.md>` lists each correction with its ID. The rush, the
hands-on run and the analysis cost `<usage and paid turns; no model name>`. The
careful build is done. Your task: measure what the corrections saved and what the rush missed.

## Steps

1. **Build record.** Check that each other ticket of the set is resolved or dropped; if one is open,
   stop and tell the owner which. For each built ticket, find the PRs that closed it. Read their
   review findings, fix commits and decision lines, the questions the owner answered during the
   build, and the agent-loop log if a loop built the set. Done when each built ticket has its PRs,
   its review rounds and its findings.
2. **Corrections.** Give each correction (a row of the analysis that changed the spec or a ticket)
   one verdict, with the build line that decides it:

   | Verdict | Meaning |
   |---|---|
   | held | the build met no problem that the correction covers; a new problem beside it is a miss |
   | hurt | the correction was wrong or caused a problem, and the build had to fix it |
   | not followed | the ticket had the correction, and the build still got it wrong |
   | not reached | no build used it, because the ticket was dropped |

   Done when each correction has a verdict and a source.
3. **Misses.** For each review finding, fix and owner question of the build that no correction
   names, say how much of that ticket the rush built, as the coordinator's verified results in the
   analysis give it (a ticket outside the rush: "not in the rush"), and what in the rush could have
   found it. Done when each finding of step 1 belongs to a correction or is a miss.
4. **Payoff.** Count the review rounds and the owner questions that the held corrections likely
   saved, and those that the hurt corrections added. A correction that was not followed saved
   nothing. A miss would occur without a rush too, so it is no cost of the rush. Mark each saving as
   an estimate. Done when one line gives the net rounds and questions and the cost beside them, for
   the owner to judge.
5. **Changes.** Propose at most 2 changes to the rush method, each against the costliest hurt
   correction or miss it would have prevented, with its cost and risk. Done when each change names
   that correction or miss.
6. **Record.** Add a `## Payoff` section to the analysis: the tables of steps 2 and 3, the line of
   step 4 and the proposed changes. Open one PR through the repo's PR rules; it closes this ticket.

## Done

Done when the PR is open, and your last message gives the line of step 4, the count per verdict, the
misses and the proposed changes, for the owner to decide.

---
