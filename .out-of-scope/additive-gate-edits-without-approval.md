# Gate-file edits that only add checks, without approval

An agent asks the owner before every edit to a gate file, also an edit that only
adds a check or adds files to a checked list. Briefs for child sessions name every
gate-file edit that the owner must confirm.

## Why this is out of scope

`user/AGENTS.md` counts every edit to a gate file as weakening. An exception for
edits that only add checks would need the agent to judge whether its own edit
weakens a gate. That judgement is the thing the rule takes away from the agent:
an edit that looks additive can still widen an ignore list, change a threshold
or skip a path. One question to the owner costs less than a gate that is weaker
than it looks.

The rule also has one meaning in every repo. A narrower definition would have to
change in `user/AGENTS.md` and in the gate-file rule of each repo.

## Prior requests

- #138: "a brief names only the gate-file edits that weaken verification"
