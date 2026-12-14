# Brief for a settle session

Fill every `<slot>` from steps 1 to 4 of the skill and the owner decisions from step 7, and write
"none" where a slot has nothing. The child starts with only this text and the repo. Its `settle`
run asks the owner for the rights and the gate-file approvals itself, so the brief gives only the
facts that the coordinator found.

```text
Settle <PR URLs, bottom to top> with the `settle` skill: <a lone PR | a stack of N PRs>, base <the base of the bottom PR>.

Facts found before this session. Check each one before you use it:
- Verdict: <settle or rework, with its reasons>. Owner decisions: <each, word for word, or none>.
- Holders: <each other session and the PRs it holds>. Leave those PRs alone.
- Gate-file diffs: <per PR, the files and the head sha>. Weaker verification: <each such diff, or none>.
- CI: <the state of the checks; the reason of each check that did not start>.
- Branches: <per PR: holds the tip of its base or not; a conflict that git merge-tree reports, or none>.
- Missing layers: <each remote branch without a PR and its commits, or none>.
- Reviews: <each blocking review and its claims, and whether a later push answered it, or none>.
- To verify: <claims of a PR body or a review that nobody checked, or none>.

Done means the repo's check command is green on the head you merge, with the command and the end of its output, or the run stopped with a report to the owner. End with one table: done, open, and what each open item needs from the owner. Send that table to the parent session with `mcp__claude-code-remote__send_message` (`session_id` `@parent`) when the run ends or waits for the owner.
```
