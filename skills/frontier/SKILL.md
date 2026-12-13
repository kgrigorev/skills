---
name: frontier
description: Ship the frontier ticket of a ticket set, from claim to PRs ready for review. Use when the owner or an agent-loop writer asks to ship the next ready ticket of a ticket set, or one named ticket.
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
Before every push, run `git fetch` and `git status`. Once a PR exists, `gh pr view <PR> --json
state -q .state` must print `OPEN`.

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
   push, and open a draft PR with the `pull-request` skill. Done when the tracker shows the
   ticket as taken.
4. **Build:** read `~/.agents/skills/implement/SKILL.md` and do its steps on the ticket. Its
   ticket fetch is step 1, and its `code-review` call is step 5. Use its
   `tdd` seams, but pick them yourself and name each in the PR with what it misses. Before the
   first commit, size the change by the reviewer's budget in `pull-request` "Open a PR". Agent
   review has no line cap. Over the budget, read its `STACKS.md` and name the layers in
   dependency order, then build them bottom up, one commit per layer. Within the budget, make one
   commit for each self-contained step. Make each commit with the `commit` skill. Before each one:
   1. Stage the step. For a layer, check that the staged diff is that layer alone and within
      the budget, and split it before you commit if it is not.
   2. In a JSON file outside the repo, write one break for each behaviour that the step adds,
      error paths included. Run `<this-skill-dir>/scripts/break-check <file>`; its header gives
      the format.
   3. Under each `caught` line, check that the test of that behaviour is what failed.
   4. For each `missed` line, add a test, stage it, and run the script again.
   5. In the PR, name each behaviour that you cannot test, with the reason.

   The script restores each file. If a run is killed, `git restore <file>` removes the break that
   it left. Keep build commits local until step 6. When a reviewer runs before a commit, tell it
   if the gate is running or has passed on that tree. Done when every criterion holds and the
   gate passes on each commit.
5. **Review:** give `code-review` the ticket as the spec and `origin/<default branch>` as the
   fixed point. Fix and review again, at most 3 rounds. Make each fix a
   `git commit --fixup=<commit>` of the commit it corrects, and correct only commits above the
   `<base>` of step 6. Then list what is left, with the reason for each finding you reject.
   Done when a round finds no new finding, or after 3 rounds.
6. **Ship:** run `git rebase --autosquash <base>`, where `<base>` is the pushed claim commit, or
   the branch point when the claim pushed nothing. The rebase changes only local commits, so no
   push needs `--force`. Open the PRs with the `pull-request` skill: one PR, or the stack that
   step 4 named, each layer's branch ending at that layer's commit. When a stack has fixups, add
   `--exec '<check command>'` to the rebase, so each layer passes on its own. A draft PR from
   step 3 is the bottom PR. Done when
   `git log <base>..HEAD` shows no `fixup!` subject and each PR is ready for review.
7. **Close:** close the ticket as the tracker doc says. If the close changes a file, commit it
   on the top PR branch and push. A fix pushed after this step updates what the close step
   wrote, in the same push. Done when the tracker doc's close is complete and pushed.

## Stop and ask

Quote the exact words at stake, and stop until the owner answers:

- **No frontier:** list each ready ticket and what blocks it.
- **Blocker closed without a fix:** ask if the ticket still stands.
- **Seams:** two seam designs compete and the ticket picks neither.
- **Criterion:** one cannot be met as written.
- **Weaker verification:** a test, check or gate would get weaker or be skipped.
- **No split:** a PR over the budget has no self-contained split.
- **Force-push:** a push would need `--force`.
- **`implement` changed:** `~/.agents/skills/implement/SKILL.md` is missing, or it no longer calls
  `tdd` and `code-review`.

Every criterion stays as written, and every test keeps its strength, until the owner answers.
