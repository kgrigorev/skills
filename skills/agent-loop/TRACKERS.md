# Trackers

Use this file for the log, and for picking, claiming and closing only when the repo has no tracker
doc and the owner chose this tracker. When `AGENTS.md` names a tracker doc (for example `docs/agents/issue-tracker.md`), its rules
win, and `frontier` follows them.

| Action | GitHub issues | `.scratch` tickets |
|---|---|---|
| Find ready tickets | `gh issue list --label <ready label> --state open --json number,title,labels,assignees` | The repo's ticket folder and its status field |
| Read a ticket | `gh issue view <n> --json title,body,comments` | Read the file |
| Claim | Assign to the owner's account | As the repo's tracker doc says (for example a commit on the default branch); else ask the owner once |
| Comment | `gh issue comment <n> --body-file <f>` | A line in the ticket file, committed with the ticket's PR |
| Close | `Closes #<n>` in the top PR | As the tracker doc says, in the ticket's PR |
| Log | An issue and its first comment | An issue on the code host's tracker |
| Close log | `gh issue close <n>` | `gh issue close <n>` on the code host |
| Review and merge | `frontier` steps 5 and 8 | `frontier` steps 5 and 8 |

Without a terminal, `gh issue view <n>` prints no comments and `--comments` prints only the
comments: always use `--json`.

## Find logs

Read every page of issues on the code host, also for `.scratch` tickets. Keep only issues with
the [log title](LOG.md).

### Open logs

"Choose the log" of [agent-loop](SKILL.md) reads open logs only:

```sh
gh api --paginate 'repos/{owner}/{repo}/issues?state=open&per_page=100' \
  --jq '.[] | select(.pull_request == null and (.title | startswith("Agent loop log:"))) | {number,title,state}'
```

### Open and closed logs

Ticket costs come from all logs:

```sh
gh api --paginate 'repos/{owner}/{repo}/issues?state=all&per_page=100' \
  --jq '.[] | select(.pull_request == null and (.title | startswith("Agent loop log:"))) | {number,title,state}'
```
