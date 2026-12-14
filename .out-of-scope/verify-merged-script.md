# A script that verifies a merged ticket

`agent-loop` has no script that verifies a writer's `merged` report. The coordinator checks
by hand that each PR is merged and that the tree of the default branch equals the tree of the
reviewed head merged onto the base.

## Why this is out of scope

The hand check has not failed. One loop log records twelve merges, each with the tree check
done by hand, and none of them was wrong.

The risk the script would remove is already bounded:

- A lone PR merges pinned to the reviewed head (`sha=<head>` in the merge call), after
  settle's `holds-tip` check. GitHub refuses the merge if the head moved.
- For a stack, `skills/pull-request/GITHUB.md` already gives the exact `merge-tree` command
  for the tree check.

The script would cost a new script and its test, a second fake `gh`, and an edit of
`scripts/check`, which is a gate file that the owner must approve. Its only caller would be
the Verify step of `agent-loop`.

To reopen this, bring a hand verification that passed although the landed tree or the merged
head was wrong.

## Prior requests

- #194: "agent-loop: add a script that verifies a merged ticket"
