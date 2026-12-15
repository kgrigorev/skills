# fact-check reuses recorded output

`fact-check` does not accept command output that the author recorded on an earlier commit
as evidence for a claim. It runs the command on the head, or reads the source.

## Why this is out of scope

The fact-check skill rests on an independent reader: a reader that did not write the text
finds more. Recorded output is the author's own evidence, so reusing it skips the check the
skill exists to make.

The measured gain is small. One run spent about ten minutes running tests again on an
unchanged head. No skill calls `fact-check` with test results in scope, so the new input
would have no caller. The rule would add several bullets to text that every fact-check run
reads.

Two cheaper paths exist today. The caller can leave claims it already saw out of the scope
it gives the reviewer. The reviewer can report a slow command as unverifiable, with what it
tried, as the Done section allows.

To reopen this, bring a second run that lost time this way, or a skill that calls
`fact-check` with test results in scope.

## Prior requests

- #200: "fact-check: reuse recorded output from an unchanged head"
