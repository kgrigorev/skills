---
name: rush-build
description: Build a ticket set fast as throwaway code with a cheap model, use the result, and correct the tickets and spec from what the build found.
argument-hint: "[ticket set]"
disable-model-invocation: true
---

# Rush build

A **rush** builds every ready ticket of one ticket set in one cheap child session, fast, on a
branch that never merges. It decides each blocker itself and logs it. The **log** is the product,
not the code: it shows where the tickets and the spec are wrong before the careful build starts.

You are the **coordinator**. You write the briefs, watch, verify, use the built software and
bring the findings to the owner. Two child sessions do the rest: the rush ([BRIEF.md](BRIEF.md))
and the analysis ([ANALYSIS.md](ANALYSIS.md)). Each brief is self-contained; the children do not
load this skill. After the careful build, a session the owner starts runs the payoff check
from a ticket ([PAYOFF.md](PAYOFF.md)).

`$ARGUMENTS` names the ticket set, as the repo's tracker doc defines it. With no argument, step 1
picks one.

## Steps

1. **Target.** List the candidate ticket sets. For each one, read every ticket's status line and
   blockers, not only the counts, and record:
   - how many tickets are ready, and how many are built already (built tickets tie the rush to
     existing code; a set with most tickets built tests little)
   - an earlier rush of this set (a `rush/` folder in the set, a rush branch): a second rush of
     the same tickets finds little new
   - a running agent loop, an open claim or an open PR on the set: the analysis will want to
     change those tickets, so the set is busy. Look in `git worktree list`, branches named after
     the set or a ticket, agent-loop logs, running sessions (`list_sessions` in the desktop app),
     ticket assignees, and open PRs that close a ticket
   - what a real run of the built software costs: paid API calls, logins, a device, a network
     service, pushes to a real host
   - whether the result is software a person can use, so step 6 has something to run

   Pick the set with the most ready, unbuilt tickets that runs free on this machine and is not
   busy. Between 10 and 25 ready tickets fits one rush. For a larger set, cut a part that holds
   every blocker of each of its tickets, prefer the tickets whose stories step 6 can reach for
   free, and leave out follow-ups that only fix shipped code. Name the tickets left out, and the
   strongest other set with the reason it loses. Done when the owner agreed the set, its cut and
   that step 9 deletes the rush branch, and each candidate has a value for each item above.
2. **Preflight.** Check each fact the brief will state, in the repo, now:
   - the check command, and that it is green on the default branch
   - the hooks (`git config core.hooksPath`, `.git/hooks`) and what each one enforces, the
     commit-message format and its length limit included
   - the agent harness guards: settings hooks, worktree shell rules, required review agents
   - the usage left in each window (`get_usage` in the desktop app); read it again after steps 4,
     6 and 7, for the payoff check's costs. Both measured rushes cost
     about 1 % of a weekly window: 16 tickets in 29 minutes and 21 tickets in 27 minutes, with
     Sonnet
   - for each user story of the spec, whether the repo's fakes or fixtures reach it, or only a
     real model or service does

   Done when each item has a value, and each brief claim that a check contradicted is fixed.
3. **Kickoff.** Fill [BRIEF.md](BRIEF.md): the order table from the native blocker links, one
   `Spec:` line per ticket, the groups not built, and the branch fate. Fast-forward the local
   default branch to the base, because the new worktree branches from it. Start the rush as a
   fresh child session in its own worktree, with the model and effort set on the session start
   (Sonnet, medium, unless the owner said otherwise); the committed brief names no model. Its
   first commit is the filled brief, so the record survives the session. Done when the child
   session runs and its first commit is the brief.
4. **Watch.** Read progress from the rush branch: `git log --format='%h %cI %s' <base>..` and the
   log headers. Read it once per ten expected tickets, or once at the end; do not steer the rush.
   Done when the rush reports the end, or stopped on a reason that its brief names.
5. **Verify.** Trust nothing in the rush report until git confirms it:
   1. Run the check command yourself on the last commit.
   2. List every test, fixture, helper and example file the rush changed:
      `git diff --stat <base>.. -- <test paths>`. Read each hunk. Name each lost or weakened
      assertion and each helper bent to fit an old test. Compare the list with the log's
      `T<n>` entries.
   3. Take commit IDs and times from git, never from the log. Map each commit subject to its
      ticket; flag a commit that holds two tickets, and a ticket that is not in the order table.
   4. Count acceptance items: done, changed, skipped.

   Done when you have the check result, the full test-edit list, the commit table and the counts.
6. **Use it.** Run the built software as its user would. Read [HANDSON.md](HANDSON.md) first.
   Ask the owner before any turn that costs money or quota, and report its cost. Done when each
   user story of the spec has a row in the story table, each finding has an `H<n>` id, and each
   ticket has a built rating: all, part or none.
7. **Analysis.** Start a fresh child session with a strong model from
   [ANALYSIS.md](ANALYSIS.md). Send it each `H<n>` finding as you have it. Done when it opened its
   PRs and sent its owner-decision list.
8. **Owner.** Bring the owner one message in the shape of the "Report" section below. Each decision
   gets its options, the cost and risk of each, and a pick. Done when the owner answered each
   decision, and each answer is in its row of `analysis.md`.
9. **Close.** The analysis PRs copy the log and the analysis to the default branch. After they
   merge, delete the rush branch and its worktree, and delete any progress timer you set. A hands-on
   bug that the shipped code also has becomes a ticket or a fix PR. File the **payoff check** in the
   ticket set: its body is [PAYOFF.md](PAYOFF.md) filled, its costs come from the usage readings of
   step 2 and the paid turns, and it is `ready-for-human` with no blocker links, because a ticket
   dropped later would block it. The owner starts it when the other tickets of the set are closed.
   Done when the branch is gone, each such bug has a ticket or PR number, and the payoff check is
   filed, merged on the default branch where tickets are files.

## Report

Write for an owner who comes back after hours or days:

1. One line of context: which set, which run, where it stands.
2. One table, one row per item: what was found, in the spec's glossary words; what it changes for
   the user; "What you do" (decide, merge, nothing).
3. The decisions, each with its options, cost, risk and your pick.
4. What you did not test, and why.

Use few ticket and blocker IDs; a reader who did not read the log must understand each row.
Name each existing test that a PR changes, with its diff, for the owner's approval.

## What a rush proves

A green check on a rush proves only that the code compiles and agrees with its own tests: tests
written after the code pass at once. Both measured rushes passed every check and still had
serious bugs that only step 6 found: a wrong status line on an approved tool call, and a save
that wrote an empty file. Rate a ticket "built" only after step 6 used it.

About 40 % of the blockers of a rush are real plan gaps (ticket, spec or order); the rest are
environment, rush mistakes or no gap at all. The rush guesses the cause; the analysis decides it.

A correction is still a guess until the careful build uses it: the payoff check measures which
corrections held, which hurt and what the rush missed.
