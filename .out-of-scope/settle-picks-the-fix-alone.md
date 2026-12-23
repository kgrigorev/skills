# settle picks the fix alone at the last stop

`settle` does not choose and apply a fix on its own after the last review round. At that stop it
shows the owner each open finding with the fix it recommends, and waits for the owner's answer.

## Why this is out of scope

The round limit is the point where a person looks again. A run that reaches it has already had three
review rounds and has not converged, so one more fix with no person in the loop is not likely to do
better.

The cost of the stop is small: the stop report already names the recommended fix, so a one-line
answer is enough.

The better lever is fewer findings that the fixes cause, not a later stop.

## Prior requests

- #186: "select the fix at the last stop, do not ask the owner"
