# settle picks the fix alone at the last stop

`settle` does not choose and apply a fix on its own after the last address pass.
At that stop it shows the owner each open finding with the fix it recommends, and
waits for the owner's answer.

## Why this is out of scope

The pass limit is the point where a person looks again. A run that reaches it has
already had three address passes and has not converged, so a fourth pass with no
person in the loop is not likely to do better. A Fixer prompt built from findings that no person read would
also put text from the PR into prompts without review, which `settle` avoids on
purpose.

The cost of the stop is small: the stop report already names the fix that the
coordinator recommends, so a one-line answer is enough. Findings that only ask for
title, body or Markdown edits already get one extra text pass that does not count
in the limit.

The better lever is fewer findings that Fixers cause themselves, not a later stop.

## Prior requests

- #186: "select the fix at the last stop, do not ask the owner"
