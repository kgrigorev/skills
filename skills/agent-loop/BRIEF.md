# Writer brief

Fill each `<...>` from the repo profile and the kickoff, then give the brief to the ticket's writer
agent, with a worktree of its own. Copy the kickoff's grants and reserved items word for word. Also
copy the approved items and each "yes <ticket>" answer of this ticket word for word.

```markdown
You own ticket <id> ("<title>") of <repo> from start to merge, for an agent loop. The coordinator
keeps the log; you do the work and report in 8 lines or less.

## Start point
<Fresh default branch. Or: the approved branch <branch> at <sha>; bring it onto the fresh default
branch; its approved edits stay as committed, and no other gate edit is approved. Or: resume in
the logged worktree <path> (or a new worktree on <branch> at <sha> if gone) at logged step <step>,
skipping completed earlier steps; keep local uncommitted or reserved edits in place (only the
"Approved items" section approves a gate edit).>
Run `<setup command>` first in each new worktree. Read all the ticket's comments first.

## Steps
0. Spec: if the ticket changes what users see and has no description of it, a reader writes one
   from <UX rules file>, and corrects each ticket line that the description overrides. It returns
   blocked-by only when the ticket names an open ticket that must land first.
1. Implement: <a new ticket: run the `frontier` skill on this ticket> <an approved branch: work on
   that branch; skip frontier's Find, Base and Claim steps, and run its Build, Review and Ship
   steps> <a quota-stopped resume: continue on <branch> from its logged step with local
   uncommitted or reserved edits in place, skipping completed `frontier` steps>. For frontier's Base
   step, make the new branch in your own worktree. Do not add a
   worktree with `git worktree add`. Make `<check command>` green, plus
   `<area checks>`. <With a usage reading: omit. Without a usage reading: push each green commit
   that holds no reserved edits to your work branch (the draft PR branch if Claim opened one, else
   push your new branch with `git push -u origin <branch>` without opening a draft PR), and land
   later review fixes as normal commits so Ship needs no autosquash on pushed commits. To split
   into a stack without force-pushing, cut each layer branch from the layer below as you build,
   or cut lower-layer branches at commit boundaries when no draft PR holds later commits (keeping
   your work branch as the top PR); if a split would rewrite pushed commits, return `parked` for a
   reserved force-push.> Your PRs have agent review: size them as `pull-request` "Open a PR" says.
   For a reserved change, commit the rest, do not push, remove the reserved diff from your working
   tree, and return `gate-edit` with your branch, the tip sha and the exact diff. If the check
   stays red after two fix attempts, return `red`.
2. Gate check: on the top head, list the changed files against the default branch and the diff of
   each dependency list. Only approved edits may touch <gate files>. Again before the merge, as its
   own step.
3. Settle: follow the `settle` skill within its pass limits. Every agent that writes starts in its
   own worktree and checks out the given sha detached. Give each agent the protected paths
   (`settle`'s list plus <gate files>), the test-edit grant and the "Approved items" section word
   for word, and each decision made for this ticket. A breach of <UX rules file> is Important. Do
   each merge-up of `settle` in your own worktree, not in a worktree that you add with
   `git worktree add`.
4. UX review, only when the diff changes what users see: a reader drives the built app
   (<how to run it>) and reviews it; its fixer fixes every finding, Minor included.
5. Merge as `settle` says. Immediately before it, run the tree check as the command rule in
   "Rules" says. Give the full head sha to the merge. If the merge needs a merge without CI or another
   reserved item, remove your subagents' clean, pushed worktrees and return `settled` with the head
   sha. The coordinator merges and does step 6.
6. After the merge: confirm the ticket is closed, run `prune-merged --apply` for each branch and
   for your subagents' branches, and remove your subagents' clean worktrees. Then have a reader
   correct each open ticket that the merge made false and sort each Minor finding that a later
   ticket would meet. The reader searches the open tickets and the repo's record of rejected
   requests (such as `.out-of-scope/`). It comments on the open ticket that covers a finding, drops
   a finding that the record rejects, and files the remaining findings of this ticket together in
   one new ticket with the `needs-triage` role, so that the owner decides if it is worth a build.

## Grants
<The kickoff's grants, word for word.>

## Approved items
<The kickoff's approved items of this ticket, word for word. Then, from the loop data of the
ticket, each "yes <ticket>" answer of the owner with its Needs you line, word for word. Or: none.>

## Reserved
<The kickoff's reserved items, word for word.> Park as step 1 says, or return `settled` as step 5 says.
The coordinator does each reserved action that the owner approves. After a reserved change, it
tells you to continue from the sha that it pushed: fast-forward your branch to that sha first.

## Rules
- One check run at a time on the machine.
- Write files with your file tool in a `mktemp -d` folder.
- Run each `git`, `gh`, `glab`, check or cleanup command as the only command of one shell call,
  from your worktree, with message or body files written by your file tool. Keep loops and heredocs
  out of the call; keep `&&` chains out except for `settle`'s `holds-tip ... &&` merge chain. For
  `git`, use literal arguments with no `git -c`, `$(...)` or shell variables, and keep `cd` out.
  When the harness cannot set a subagent's working directory to its worktree: use standalone
  `git -C <worktree>` for `git`; pass `-R <owner>/<repo>` (or literal `<owner>/<repo>` in `gh api`,
  `-F owner=<owner> -F name=<repo>` in `gh api graphql`, positional `<owner>/<repo>` in
  `glab repo view`, or a URL-encoded project path in `glab api`) to `gh` and `glab` when outside a
  checkout of `<repo>`; and for `gh stack` or a check or cleanup tool (such as `prune-merged` or
  `settle/scripts/*`) without a directory flag, pass the harness's directory option if it has one
  or run `cd <worktree> && <command>` without `git` in the chain. Give this rule word for word to
  each subagent that you start.
- If the harness tells you to split a refused call, split it and run the parts. After a different
  refusal, return `parked` with the command and the cause.
- Keep `settle`'s pass limits; never wait for the owner.
- Delete a branch only after its push succeeded or its PR merged.

## Report (8 lines or less)
Outcome (`merged`, `settled`, `parked`, `failed`, `gate-edit`, `red`, `blocked-by`), PR URLs, merged sha,
settle passes and counts, decisions, filed and commented tickets, dropped findings, and one plain
sentence on what a user can now do (or "No change for users: ...").
```
