# Analysis brief

Fill each `<...>` slot and send the text between the lines to a fresh session with a strong model.

---

# Analysis of the <ticket set> rush

A cheap session built the ticket set `<ticket set>` as throwaway code on `<rush branch>` (base
`<sha>`). Its log is `<set folder>/rush/log.md` on that branch. The coordinator verified the run;
its results: `<check result, test-edit list, commit table, acceptance counts, built rating per
ticket>`. Hands-on findings arrive as `H<n>` messages while you work. Your task: decide what the
rush shows about the plan, and correct the tickets and the spec.

## Steps

1. **Freeze check.** List the running agent loops, claims and open PRs on this set. A ticket that
   one of them holds gets findings only, sent to the coordinator for the owner; you do not edit
   it. Look in `git worktree list`, branch names, agent-loop logs, running sessions
   (`list_sessions` in the desktop app), ticket assignees and open PRs. Done when each held
   ticket is named.
2. **Causes.** Work against the current default branch, not the rush base. For each blocker, wrong
   ticket text, `F` note, item of the Summary's "Work that no ticket covers" and `H<n>` finding,
   decide the cause from the sources yourself; the rush's guess is a hint only:

   | Cause | Meaning | Changes the plan |
   |---|---|---|
   | ticket gap | the ticket is wrong, missing a fact, or silent | yes |
   | spec gap | the spec is wrong or silent | yes |
   | order gap | a ticket needs one that comes later | yes |
   | environment | the machine, a tool or an access was missing | no |
   | rush mistake | the source was right; the rush missed it | no |
   | no gap | the rush's choice was the obvious one | no |

   Record the source line that decides each cause. Done when each item has a cause and a source.
3. **Test edits.** For each `T` entry and each test edit in the coordinator's list, decide with
   `git log -S` whether the rule or the test came first. A test older than its rule is out of
   date; a rule older than its test means the rush broke something. Done when each edit has a
   verdict.
4. **Method lessons.** Name the patterns behind the plan gaps, for the next ticket set: a probe
   hidden in a build ticket; a contract across a seam that no ticket states; a test a change
   breaks that the ticket does not name; a spec rule that a new code path misses; a ticket too
   large to build in one pass; a missing "what the user sees" block. Done when each plan gap
   belongs to a lesson or is marked one-off.
5. **Owner decisions.** List each question only the owner can answer, with its options, the cost
   and risk of each, and your pick. Write none of the answers into the spec or the tickets
   before the owner answers. Done when the list is sent to the coordinator, for the owner.
6. **Corrections.** Write `<set folder>/rush/analysis.md`: the coordinator's verified results, the
   cause counts, one row per plan gap with its ID (the log's or the `H` ID, or one you give) and its
   source, the test-edit verdicts, the method lessons and the decisions. Copy the rush log and the
   rush brief next to it. Then correct the spec and the tickets that are not held, as small PRs, one
   concern each, through the repo's PR rules. Have an independent agent fact-check each PR's claims
   against the code before you open it. Where the tickets are tracker issues, a correction is one
   issue edit per concern, and `analysis.md` goes to the project's docs or research folder. Then
   write into each row of `analysis.md` the PR, issue edit or owner decision that corrects it. Done
   when each plan gap has a PR or an owner decision named in its row, and each PR passed the
   fact-check.

## Done

Done when the PRs are open, the coordinator has the owner-decision list, and your last message
lists the PRs, the cause counts and each held ticket with its findings.

---
