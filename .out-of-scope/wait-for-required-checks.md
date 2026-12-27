# A script that waits for the required checks

`pull-request` has no script that waits until the required checks of a PR are complete. The agent
reads the check runs itself, as `skills/pull-request/GITHUB.md` "Checks and reviews" says.

## Why this is out of scope

The script would wait only for the checks that the rules of the base branch require. When this was
decided, only this one of the owner's four active repos had required checks. In the other three, the
script would find none and exit 0 at once, also while a check still runs.

Two reports asked for the script. The present text covers both causes:

- A polling loop stopped before GitHub showed a required check. "Checks and reviews" now says to
  read again until each run is completed, also one that is not required. A required context with
  no run and no status is pending.
- A writer of an agent loop ended its turn while the checks still ran. The coordinator of
  `agent-loop` verifies each report, so the ticket did not get lost.

The script could cost more than 200 lines with its test, a second fake `gh`, and an edit of
`scripts/check`, which is a gate file that the owner must approve.

To reopen this, bring a merge that went ahead of a required check although the agent followed
"Checks and reviews".

## Prior requests

- #158: "add a script that waits for the required checks"
