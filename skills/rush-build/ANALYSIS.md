# Analysis

The coordinator follows these steps in its own session after step 6 of the skill. Decide what the
rush shows about the plan, and correct the tickets and the spec. The inputs are the rush log
(`<set folder>/rush/log.md` on the rush branch), the verified results of the skill's step 5, and
the story table and `H<n>` findings of the skill's step 6.

Give the cause tables and each fact-check to subagents. A cause-table brief names the log path,
the item IDs it owns and the default branch, and asks for one row per item. A fact-check brief
names the PR, its commits and the default branch, and asks for one row per claim.

## Steps

1. **Freeze check.** List the running agent loops, claims and open PRs on this set. A ticket that
   one of them holds gets findings only, for the owner; you do not edit it. Look in
   `git worktree list`, branch names, agent-loop logs, running sessions (`list_sessions` in the
   desktop app), ticket assignees and open PRs. Do this check again before each later PR. Done
   when each held ticket is named.
2. **Causes.** Work against the current default branch, not the rush base. For each blocker, wrong
   ticket text, `F` note, item of the Summary's "Work that no ticket covers" and `H<n>` finding,
   decide the cause from the sources; the rush's guess is a hint only:

   | Cause | Meaning | Changes the plan |
   |---|---|---|
   | ticket gap | the ticket is wrong, missing a fact, or silent | yes |
   | spec gap | the spec is wrong or silent | yes |
   | order gap | a ticket needs one that comes later | yes |
   | environment | the machine, a tool or an access was missing | no |
   | rush mistake | the source was right; the rush missed it | no |
   | no gap | the rush's choice was the obvious one | no |

   Record the source line that decides each cause. Done when each item has a cause and a source.
3. **Test edits.** For each `T` entry and each test edit in the list of the skill's step 5, decide
   with `git log -S` whether the rule or the test came first. A test older than its rule is out of
   date; a rule older than its test means the rush broke something. Done when each edit has a
   verdict.
4. **Method lessons.** Name the patterns behind the plan gaps, for the next ticket set: a probe
   hidden in a build ticket; a contract across a seam that no ticket states; a test a change
   breaks that the ticket does not name; a spec rule that a new code path misses; a ticket too
   large to build in one pass; a missing "what the user sees" block. Done when each plan gap
   belongs to a lesson or is marked one-off.
5. **Owner decisions.** List each question only the owner can answer, in words that a reader who
   did not read the code understands: what the user sees with each option, its cost and risk, and
   your pick. Write none of the answers into the spec or the tickets before the owner answers.
   Done when the list is ready for step 8 of the skill.
6. **Corrections.** Write `<set folder>/rush/analysis.md`: the verified results of the skill's step
   5, the story table of the skill's step 6, the cause counts, one row per plan gap with its ID (the
   log's or the `H` ID, or one you give) and its source, the test-edit verdicts, the method lessons
   and the decisions. Copy the rush log and the rush brief next to it. Then correct the spec and the
   tickets that are not held, as small PRs, one concern each, through the repo's PR rules. Have an
   independent agent fact-check each PR's claims against the code before you open it. Where the
   tickets are tracker issues, a correction is one issue edit per concern, and `analysis.md` goes to
   the project's docs or research folder. Then write into each row of `analysis.md` the PR, issue
   edit or owner decision that corrects it. When the owner answers while the PRs are open, add each
   answer as a commit to the PR that edits those lines, and fact-check it again. An answer that no
   open PR covers gets a new small PR, and its row in `analysis.md` names that PR. An answer pushed
   to a PR that the owner already approved needs a new merge question. Done when each plan gap has a
   PR or an owner decision named in its row, and each PR passed the fact-check.
