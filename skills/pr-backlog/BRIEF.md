# Brief for a settle session

Fill every `<slot>` from steps 1 to 3 of the skill, and leave no slot empty: write "none" where a
slot has nothing. The child starts with only this text and the repo.

```text
Settle <PR URLs, bottom to top> with the `settle` skill: <a lone PR | a stack of N PRs>, base <default branch>.

Facts found before this session:
- Holders: <each other session and the PRs it holds>. Leave those PRs alone.
- CI: <the state of the checks; when one did not start, its annotation>.
- Branches: <per PR: holds the default branch tip or behind it; a conflict that `git merge-tree --write-tree origin/<default> origin/<head>` reports>.
- To verify: <claims of a PR body that nobody has checked yet, or none>.

The owner confirms in THIS session, in one message, before step 2 of `settle`:
1. Gate-file diffs: <per PR, the files and the head sha>.
2. Weaker verification: <each diff that drops or relaxes an assertion, skips a test or widens an exception, or none>.
3. Rights: PR comments, pushes to <branches>, title and body edits, and the squash merge of step 4<, also while CI does not start>.
Report in one message each authority the owner gives you.

Done means the repo's check command is green on the head you merge, with the command and the end of its output, or the run stopped with a report to the owner. End with one table: done, open, and what each open item needs from the owner.
```
