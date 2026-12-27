---
name: frontier
description: Ship the frontier ticket of a ticket set, from claim to a PR ready for review, and merge it when the owner or the brief says so. Use when the owner or an agent-loop writer asks to ship the next ready ticket of a ticket set, or one named ticket.
argument-hint: <ticket set or ticket>
---

# Ship the frontier ticket

The **frontier ticket** of a ticket set is the ticket that the fetch of the repo's issue tracker
doc gives. `AGENTS.md` names that doc, usually `docs/agents/issue-tracker.md`. The doc says how
to do three things:

- **Fetch** the next ticket of a ticket set (a `.scratch` folder, a label or a map issue) that is
  ready for an agent, has no open blocker and is not taken.
- **Claim** a ticket, so that the next run skips it.
- **Close** a ticket the way the tracker closes work.

This skill follows Matt Pocock's `implement` skill and uses the tracker doc that
`setup-matt-pocock-skills` writes. `implement` sets `disable-model-invocation`, so the Skill tool
cannot start it. Step 4 reads its installed text instead, so this skill follows each version that
`user/global-skills` pins, and that text calls `tdd` and `code-review` with the Skill tool. If the
repo lacks the tracker doc, or the doc does not say how to do one of the three, stop and name what
is missing.

`$ARGUMENTS` is a ticket set or one ticket. Ship a named ticket when it meets the three conditions
of the fetch: ready for an agent, no open blocker and not taken. Otherwise, say which condition it
fails. With no argument, ask for the ticket set.

The repo's `AGENTS.md` names the check command and the rules for pushes and weaker verification.
Before every push, run `git fetch` and `git status`. Once a PR exists,
`gh api 'repos/{owner}/{repo}/pulls/<PR>' -q .state` must print `open`.

## Steps

1. **Find:** run `git fetch` and fetch the frontier ticket, or read the named ticket and check
   the three conditions of the fetch. State its number and title, and the version that you read.
   Done when your reply gives these three items and, for a named ticket, the result of each
   condition.
2. **Base:** make a worktree on a new branch from a fresh `origin/<default branch>`. Read the
   project's `AGENTS.md` and run its setup command (such as a dependency install) one time, if
   it has one. Done when the worktree is on the new branch and the setup command, if the
   project has one, passes there.
3. **Claim:** claim the ticket before any other work. If the claim changes a file, commit it,
   push, and open a draft PR with the `pull-request` skill. When one part of the ticket must run in
   production before the next one is safe, split the ticket now, as "Live first" of that skill says.
   Done when the tracker shows the ticket as taken.
4. **Build:** read `~/.agents/skills/implement/SKILL.md` and do its steps on the ticket. Its
   ticket fetch is step 1, and its `code-review` call is step 5. Use its
   `tdd` seams, but pick them yourself and name each in the PR with what it misses. Make one
   commit for each self-contained step with the `commit` skill. Before each commit:
   1. Stage the step.
   2. Break each behaviour that the step adds, error paths included, one at a time.
   3. Undo each break with `git restore <file>`. If the file has unstaged work, edit it back.
   4. For each break that no test caught, add a test and stage it. Break the code again, see
      the test fail, and undo the break.
   5. In the PR, name each behaviour that you cannot test, with the reason.

   Keep build commits local until step 6. When a reviewer runs before a commit, tell it if the
   gate is running or has passed on that tree. Done when every criterion holds and the gate passes.
5. **Review:** run review rounds until one reports no Critical and no Important finding, at most 3.
   This is the only review loop of the ticket.
   - **Round 1:** for product code, SQL or infrastructure, give `code-review` the ticket as the
     spec and `origin/<default branch>` as the fixed point. It starts two Reviewers. For agent
     text, tooling, config or docs, start one Reviewer with both of its briefs. A docs change of a
     few lines needs only the check command. When the diff is too big for one Reviewer to read in
     full and check each claim, divide its files into parts. Then, in place of the
     Reviewers above, one Reviewer with both briefs reads each part, and one more checks each
     criterion of the ticket and the problems between the parts.
   - **Later rounds:** one fresh Reviewer reads the commits of each changed branch since its last
     review, with only the conflict resolutions of the merges:
     `git log -p --first-parent --remerge-diff <last reviewed commit>..<branch>`. After the rebase
     of step 6, the last reviewed commit of each branch is its rebased head, because the tree is
     unchanged. Give the Reviewer the findings of the round before and your evidence for each
     finding that you reject. It says for each one if it is closed.

   Give each Reviewer a worktree of its own, detached at the head, and add this to its brief:

   > Quote the line of the ticket, the standards or the ADR that the code breaks. Run the code to
   > break it: races, wrong input, a second caller. The check command is green on this head, so run
   > only the tests that a finding needs. Give each finding a level. Critical: wrong behavior, data
   > loss, a security hole, an unmet requirement. Important: a real defect on an edge or error path,
   > a breach of a repo rule, a new test that stays green when the behavior it checks is broken, an
   > edit after which an existing test, check or gate can catch less. A missing test is Important
   > only for a line that guards data, security, a ticket criterion, a bug that occurred or an error
   > that the user sees. Minor: all else, and always wording, PR text and ticket bookkeeping.

   Fix each Critical and Important finding for every input of the same kind. Fix a Minor finding
   only together with them: after a clean round, list it. Make each fix a
   `git commit --fixup=<commit>` of the commit it corrects, and correct only commits above the
   `<base>` of step 6. A fix of a pushed commit is a normal commit. A later commit that changes
   code or tests, SQL, config and agent text included, gets later rounds of its own, at most 2.
   Done when the last round reports no Critical and no Important finding and no such commit came
   after it, or when "Rounds" below stops you.
6. **Ship:** run `GIT_SEQUENCE_EDITOR=true git rebase -i --autosquash <base>`, where `<base>` is
   the pushed claim commit, or the branch point when the claim pushed nothing. Keep the `-i`: Git
   before 2.44 ignores `--autosquash` without it. The rebase changes only local commits, so no
   push needs `--force`. Open the PR with the `pull-request` skill: one PR for the ticket, at any
   size, or mark the draft PR from step 3 as ready. When you split the ticket into a stack, the
   draft PR is the bottom PR. Done when
   `git log <base>..HEAD` shows no `fixup!` subject, the rebase left the tree of the head
   unchanged, and each PR is ready for review.
7. **Close:** close the ticket as the tracker doc says. If the close changes a file, commit it
   on the PR branch (the top one when you split the ticket) and push. A fix pushed after this step updates what
   the close step wrote, in the same push. Done when the tracker doc's close is complete and pushed.
8. **Merge:** only when the owner's words or your writer brief give the merge. Otherwise, stop
   with the PRs ready for review.
   1. Run `git fetch origin`. When the bottom branch does not hold the tip of the default branch,
      merge the default branch into it and merge up each layer (`pull-request` `STACKS.md`). In a
      conflict, keep each statement, check and test of both sides that is still true. For
      each of these merges, when `git show --format= --remerge-diff <merge>` prints a diff, the
      merge is a later commit of step 5, and its Reviewer reads that output. A merge that prints
      nothing needs no review.
   2. Run the check command on the top head, and give the end of its output in your reply. Then push
      each branch that changed.
   3. Head check: run `git fetch origin`. The top `origin/<branch>` must be the head that the
      check passed on, and hold each lower one (`git merge-base --is-ancestor`). Otherwise, stop:
      another push is on a branch.
   4. Merge that head as `pull-request` says for one PR or for a stack. Start the merge command, or
      its `msg=` line, with
      `<settle skill dir>/scripts/holds-tip <default branch> <top head> &&`; for a stack that merges
      one PR at a time, only before the first merge. Exit 1 means that the default branch moved: go
      back to 1. A third exit 1, or exit 2, stops you.
   5. Run `prune-merged` as `pull-request` "Clean up" says.

   Done when GitHub shows each PR as merged and its "Merge a stack" tree check, for a stack,
   passes.

## Stop and ask

Quote the exact words at stake, and stop until the owner answers:

- **No frontier:** list each ready ticket and what blocks it.
- **Blocker closed without a fix:** ask if the ticket still stands.
- **Seams:** two seam designs compete and the ticket picks neither.
- **Criterion:** one cannot be met as written.
- **Weaker verification:** a test, check or gate would get weaker or be skipped.
- **No Reviewer:** the harness cannot start one, and no coordinator starts it for you. Merge
  nothing.
- **Rounds:** a Critical or Important finding is open after the last round. Merge nothing. Give each
  one with its defect, its file and line, and the fix that you recommend. When fixes broke the same
  part two times in a row, recommend a new design of that part.
- **No split:** a PR that a person reviews is over its budget and has no self-contained split.
- **Force-push:** a push would need `--force`.
- **`implement` changed:** `~/.agents/skills/implement/SKILL.md` is missing, or it no longer calls
  `tdd` and `code-review`.

Every criterion stays as written, also when a split moves it to a new ticket, and every test keeps
its strength, until the owner answers.
