# Cloud sessions

- **Skill update:** when `CLAUDE_CODE_REMOTE` is `true`, start the session with
  `git -C /root/src/skills pull -q --ff-only && /root/src/skills/user/install`. The cloud VM starts
  from a snapshot, and the cloud makes a new snapshot only after about seven days. Changed skills
  apply in this session, changed instructions from the next session. If the command is not
  satisfactory, give its output to me in one line and continue with the task.
- **aeon tags:** in the `aeon` checkout, run
  `git fetch -q origin 'refs/tags/archive/*:refs/tags/archive/*'` once at session start. The
  setup script cannot fetch them, because the build has no GitHub login, and
  `mise run layout:check` fails without them.
