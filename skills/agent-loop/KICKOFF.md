# Kickoff template

The coordinator fills this in "Start" step 3 and shows it to the owner in chat. The coordinator
fills the Goal and the deadline as step 3 says. Each other `<...>` is the owner's choice: the
coordinator proposes the value in the template and asks. The owner can change each value, removes
a line to not give it, and says yes to the whole text.

```markdown
Agent loop on <owner/repo>, ticket set <ticket set>. Agreed with the owner on <UTC date>.

## Goal and limits

- Goal: merge <as many tickets as the limits allow | these tickets in this order, each with its
  ticket cost: ...>, before <UTC date and time of the weekly reset>.
- Scope: the tickets of <ticket set>. Retro tickets do not count.
- Quota: start limit <85>%, park limit <90>%. Without a usage reading: at most <n> tickets.
- Parallel: <one ticket at a time | up to n tickets when they touch different areas>.

## Grants for this loop

- Merge a PR or stack when its last review round reports no Critical and no Important finding, the
  check is green, the gate check passes and all CI checks pass. I do not review these PRs.
- Merge without CI: when the CI checks of such a PR or stack do not start, the coordinator
  merges it with a normal merge after `<check command>` and `<area checks>` pass on its top head
  merged with the default branch. When the merge stops, the ticket goes to Needs you.
- Test edits: the writer and the fixers may relax an assertion of an existing test, snapshot or test
  fixture when ticket text that I wrote or approved before this loop asks for it. They must
  not delete or skip a test. This grant wins over a ticket line that says to ask me before an edit
  of an existing test.
- Decisions: decide routine questions yourself and record each one.
- Tickets: claim, release, label and comment on tickets, and create tickets.
- Stacks: rebase and resubmit the loop's own stacks; merge the default branch into a stack's
  bottom branch with a merge commit.
- Cleanup: remove merged branches and the loop's clean, pushed worktrees with prune-merged.

## Reserved for me

Each goes to the "Needs you" queue with the exact diff:

- A change to a gate file of the repo profile, a new dependency, a deleted or
  skipped test, a weaker test that the grants do not allow.
- An admin merge, a change to branch protection or required checks, a skipped hook or check, a
  merge without CI that the grants do not allow, any other force-push.
- Work outside this repo. <Other items.>

## Start state

<Approved items: ticket, branch, what is approved. Or: none.>
```
