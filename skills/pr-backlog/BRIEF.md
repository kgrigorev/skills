# Brief for a settle session

Fill every `<slot>` from steps 1 to 3 of the skill, and write "none" where a slot has nothing. The
child starts with only this text and the repo. Its `settle` run asks the owner for the rights and
the gate-file approvals itself, so the brief gives only the facts that the coordinator found.

```text
Settle <PR URLs, bottom to top> with the `settle` skill: <a lone PR | a stack of N PRs>, base <the base of the bottom PR>.

Facts found before this session:
- Holders: <each other session and the PRs it holds>. Leave those PRs alone.
- Gate-file diffs: <per PR, the files and the head sha>. Weaker verification: <each such diff, or none>.
- CI: <the state of the checks; the reason of each check that did not start>.
- Branches: <per PR: holds the tip of its base or not; a conflict that git merge-tree reports, or none>.
- To verify: <claims of a PR body that nobody checked, or none>.

Done means the repo's check command is green on the head you merge, with the command and the end of its output, or the run stopped with a report to the owner. End with one table: done, open, and what each open item needs from the owner.
```
