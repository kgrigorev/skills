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

You are the **coordinator**; run this skill on a strong model. You write the rush brief
([BRIEF.md](BRIEF.md)), watch, verify, use the built software, run the analysis
([ANALYSIS.md](ANALYSIS.md)) and bring the findings to the owner. The rush is a child session; its
brief is self-contained, and it does not load this skill. You run the analysis in this session,
because the app refuses to start a session from a turn that a child's note started: a separate
analysis session waits for the owner's click. After the careful build, a session the owner starts
runs the payoff check from a ticket ([PAYOFF.md](PAYOFF.md)).

`$ARGUMENTS` names the ticket set, as the repo's tracker doc defines it. With no argument, step 1
picks one.

## Steps

1. **Target.** With an argument, the set is given. Without one, list the candidate ticket sets.
   For the given set, or for each candidate, read every ticket's status line and blockers, not
   only the counts, and record:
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
   - the check command's wall time, from one run on the default branch. The rush runs it once per
     ticket and again after each fix of a red check, so it sets the rush's time

   Pick the set with the most ready, unbuilt tickets that runs free on this machine and is not
   busy. Between 10 and 25 ready tickets fits one rush. For a larger set, cut a part that holds
   every blocker of each of its tickets, prefer the tickets whose stories step 6 can reach for
   free, and leave out follow-ups that only fix shipped code. Name the tickets left out. Without an
   argument, also name the strongest other set with the reason it loses.

   Estimate the rush: its wall time as tickets × (2 min + 4 × check time), and its usage from the
   closest row of this table, marked as a guess. The factor 4 comes from rushes that had no inner
   loop (step 2), so the estimate is an upper bound:

   | Tickets | Check | Wall time | Usage |
   |---|---|---|---|
   | 16 | seconds | 29 min | about 1 % of a weekly window |
   | 21 | not recorded | 27 min | about 1 % of a weekly window |
   | 25 | about 5 min | 8 h 33 min | up to 29 % of a weekly window; other sessions ran |

   Done when the owner agreed the set, its cut, the estimate and that step 9 deletes the rush
   branch, and the set (each candidate, without an argument) has a value for each item above.
2. **Preflight.** Check each fact the brief will state, in the repo, now:
   - the install command, and a test command that the check skips, with the tickets that need it
   - the check command, and that it is green on the default branch (step 1 timed it). When it is
     red, fix the cause in a small PR, push its branch, and make that branch the rush's base, so
     the rush does not wait for the merge. An edit that makes an existing test weaker needs the
     owner's approval of the exact diff. Ask the owner to merge the fix PR when its checks pass,
     while the owner is present
   - the inner loop: a command that formats one file, a command that tests one package, and a
     command that lints one module. Write each one as a single command that runs from the repo
     root with the check's environment (a `-C` flag, its environment variables), run it in that
     form, and record its wall time
   - the hooks (`git config core.hooksPath`, `.git/hooks`) and what each one enforces, the
     commit-message format and its length limit included
   - the agent harness guards: settings hooks (a format hook that runs only after the Write and
     Edit tools), worktree shell rules, required review agents
   - the usage left in each window (`get_usage` in the desktop app); read it again after steps 4,
     6 and 7, for the payoff check's costs
   - for each user story of the spec, whether the repo's fakes or fixtures reach it, or only a
     real model or service does

   Done when each item has a value, and each brief claim that a check contradicted is fixed.
3. **Kickoff.** Fill [BRIEF.md](BRIEF.md): the base (the default branch, or the pushed fix branch of
   step 2) at its full 40-character SHA, the set, spec and glossary paths, the commit type and
   scope, the commands and times of steps 1 and 2, the order table from the native blocker links,
   the spec sections in each ticket's Spec column (the sections the ticket names, or the sections of
   the stories it names), the repo facts of step 2, the groups not built, and the branch fate. Start
   the rush from the base: fast-forward the local default branch to it, or pass the fix branch of
   step 2 as the session's source branch. Start it as a fresh child session in its own worktree,
   with the model and effort set on the session start (Sonnet, medium, unless the owner said
   otherwise); the committed brief names no model. Its first commit is the filled brief, so the
   record survives the session. Done when the child session runs and its first commit is the brief.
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
   user story of the spec has a row in the story table, the use-over-time run has its verdict
   line, each finding has an `H<n>` id, and each ticket has a built rating: all, part or none.
7. **Analysis.** Follow [ANALYSIS.md](ANALYSIS.md) in this session. Done when its PRs are open and
   its owner-decision list is ready.
8. **Owner.** Bring the owner one message in the shape of the "Report" section below. Each
   decision gets its options, the cost and risk of each, and a pick. Ask each open question once:
   when a child's note or a timer wakes you and nothing that the owner must decide has changed,
   end the turn with no message. Write each answer into the PRs as ANALYSIS.md step 6 says. Then
   file the records: a ticket or fix PR for each hands-on bug that the shipped code also has, and
   the **payoff check** in the ticket set. The payoff check's body is [PAYOFF.md](PAYOFF.md)
   filled, its costs come from the usage readings of step 2 and the paid turns, and it is
   `ready-for-human` with no blocker links, because a ticket dropped later would block it; the
   owner starts it when the other tickets of the set are closed. Where tickets are files, each
   record is a PR. After the last of these commits, merge all open PRs of the run (the fix PR of
   step 2 too, if it is still open) into one scratch tree, base first and then by PR number, and
   run the check command and the repo's docs check, if it has one, on the result. When it is
   green, ask for all the merges in one message, in that order, so that one merge round lands
   all. Done when the owner answered each decision, each answer is in its row of `analysis.md`,
   each such bug and the payoff check has a ticket or PR number, the trial merge is green, and the
   owner answered the merge message.
9. **Close.** After all PRs of the run have merged, delete each branch and worktree of the run
   (the rush's, the fix branch of step 2, the analysis branches) and any progress timer you set.
   Remove the worktree this session runs in last, or name it in your last message to the owner.
   Done when the branches and worktrees are gone.

## Report

Write for an owner who comes back after hours or days:

1. One line of context: which set, which run, where it stands.
2. One table, one row per item: what was found, in the spec's glossary words; what it changes for
   the user; "What you do" (decide, or nothing; the merges come in one later message).
3. The decisions, each in words that a reader who did not read the code understands: what the
   user sees with each option, its cost and risk, and your pick.
4. What you did not test, and why.
5. The sessions of this run that the owner can archive now.

Use few ticket and blocker IDs; a reader who did not read the log must understand each row.
Name each existing test that a PR changes. Give the diff of each one that gets weaker, for the
owner's approval.

## What a rush proves

A green check on a rush proves only that the code compiles and agrees with its own tests: tests
written after the code pass at once. Each measured rush passed every check and still had
serious bugs that only step 6 found: a wrong status line on an approved tool call, a save that
wrote an empty file, a push that printed an error line when it worked. Rate a ticket "built" only
after step 6 used it.

In two measured rushes, 40 % and 29 % of the blockers were real plan gaps (ticket, spec or
order); the rest were environment, rush mistakes or no gap at all. The rush guesses the cause; the
analysis decides it.

A correction is still a guess until the careful build uses it: the payoff check measures which
corrections held, which hurt and what the rush missed.
