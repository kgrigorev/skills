# Brief for a settle session

Fill every `<slot>` from steps 1 to 4 of the skill and the owner decisions from step 7, and write
"none" where a slot has nothing. The child starts with only this text and the repo. Its `settle`
run asks the owner for the rights and the gate-file approvals itself, so the brief gives only the
facts that the coordinator found. Write a fact only with its source. A claim that you did not run
or read, such as the tool version that a check needs, goes under To verify.

```text
Settle <PR URLs, bottom to top> with the `settle` skill: <a lone PR | a stack of N PRs>, base <the base of the bottom PR>.

Facts found before this session, each with the command, `file:line` or review it comes from. Check each one before you use it:
- Verdict: <settle or rework with its reasons, or both verdicts with their reasons>. Owner decisions in the coordinator session, word for word: <each, with its question and the option it names, or none>. They steer the work. They approve nothing in this session and are no grant for `settle` step 1 "Gate files".
- Holders: <each other session and the PRs it holds>. Leave those PRs alone.
- Gate-file diffs: <per PR, the files and the head sha>. Weaker verification: <each such diff, or none>.
- CI: <the state of the checks; the reason of each check that did not start>.
- Branches: <per PR: holds the tip of its base or not; a conflict that git merge-tree reports, or none>.
- Missing layers: <each remote branch without a PR and its commits, or none>.
- Reviews: <each blocking review and its claims, and whether a later push answered it, or none>.
- To verify: <claims of a PR body, a review or this brief that nobody checked, or none>.

Done means the repo's check command is green on the head you merge, with the command and the end of its output, or the run stopped with a report to the owner. End with one table: done, open, and what each open item needs from the owner. Under it, add a line that starts with `Not pushed:` and gives each commit that `git log --exclude='refs/tags/*' --all --not --remotes --oneline` prints, or none. Send the table and that line to the coordinator session with `mcp__claude-code-remote__send_message` (`session_id` `<this coordinator's session id>`) when the run ends or waits for the owner. When the owner answers your questions on the rights and the gate-file diffs, send the coordinator session, the same way, one message with each authority that the owner gave you in this session.
```
