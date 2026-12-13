# GraphQL-free stack tools

The `pull-request` skill does not port its stack tools to REST. These tools are
`gh stack`, `scripts/land-squash-stack` and `scripts/prune-merged`.

## Why this is out of scope

Some harnesses refuse GitHub GraphQL. The skill handles this with one rule at the
top of `skills/pull-request/GITHUB.md`: use the REST calls, and stop before a step
that only GraphQL can do. A REST port of the stack tools would not remove that stop.

- A stack merge must first know whether GitHub linked the stack and whether the base
  branch has a merge queue. GitHub gives the stack link only through GraphQL. So a
  REST `land-squash-stack` still stops at the same place, after a port of several
  hundred lines of scripts and test doubles.
- `prune-merged` cleans up local branches and worktrees. In a cloud session the
  machine is thrown away after the session, so a REST version saves nothing there.
- The PR edits in "Build a stack" run after `gh stack submit` or `gh stack link`,
  which need GraphQL. A REST route for those edits is never reached. Without
  `gh stack`, the REST create command already sets the title, the body and the
  assignee.

A REST path for a lone PR is in scope: it needs no stack query.

## Prior requests

- #124: "use REST calls in land-squash-stack and prune-merged"
- #151: "give a REST route for PR edits in Build a stack"
