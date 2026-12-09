# Cloud sessions

- **Skill update:** when `CLAUDE_CODE_REMOTE` is `true`, before your first reply, run
  `git -C /root/src/skills pull -q --ff-only && /root/src/skills/user/install`. The cloud VM starts
  from a snapshot, and the cloud makes a new snapshot only after about seven days. Changed skills
  apply in this session, changed instructions from the next session. If the command is not
  satisfactory, give its output to me in one line and continue with the task.
- **aeon history and tags:** in the `aeon` checkout, run
  `git fetch -q origin 'refs/tags/archive/*:refs/tags/archive/*'` once at session start. If
  `git rev-parse --is-shallow-repository` prints `true`, also run `git fetch -q --unshallow origin`.
  The setup script cannot fetch, because the build has no GitHub login. Without the tags,
  `mise run layout:check` gives an error. In a shallow clone, a merge of `origin/main` stops with
  "refusing to merge unrelated histories".
- **Branch after a merge:** the cloud gives the session one branch name and does not accept a
  force push. After the merge of the PR of that branch, push the next change to a new branch from
  fresh `origin/main`.
