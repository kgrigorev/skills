# Trackers

Use this file for the log, and for picking, claiming and closing only when the repo has no tracker
doc and the owner chose this tracker. When `AGENTS.md` names a tracker doc (for example `docs/agents/issue-tracker.md`), its rules
win, and `frontier` follows them.

| Action | GitHub issues | GitLab issues | `.scratch` tickets |
|---|---|---|---|
| Find ready tickets | `gh issue list --label <ready label> --state open --json number,title,labels,assignees` | `glab issue list --label <ready label> --output json` | The repo's ticket folder and its status field |
| Read a ticket | `gh issue view <n> --json title,body,comments` | `glab issue view <n> --comments --output json` | Read the file |
| Claim | Assign to the owner's account | Assign | As the repo's tracker doc says (for example a commit on the default branch); else ask the owner once |
| Comment | `gh issue comment <n> --body-file <f>` | `glab issue note <n> --message <text>` | A line in the ticket file, committed with the ticket's PR |
| Close | `Closes #<n>` in the top PR | `Closes #<n>` in the top MR | As the tracker doc says, in the ticket's PR |
| Log | An issue and its first comment | An issue and its first note | Two files in the coordinator's folder |
| Review and merge | `settle` | Park at the settle step: `settle` supports GitHub PRs only | `settle` when the code host is GitHub |

Without a terminal, `gh issue view <n>` prints no comments and `--comments` prints only the
comments: always use `--json`.
