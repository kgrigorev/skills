# Cloud sessions

- **Skill update:** when `CLAUDE_CODE_REMOTE` is `true`, before your first reply, run
  `git -C /root/src/skills pull -q --ff-only && /root/src/skills/user/install`. If the command is
  not satisfactory, give its output to me in one line and continue with the task. The cloud VM
  starts from a snapshot, and the cloud makes a new snapshot only after about seven days. Changed
  skills apply in this session, changed instructions from the next session. A skill that loaded
  before the update, such as a slash command in the first message, keeps its previous text, also
  after a second Skill call. Thus, read its `~/.claude/skills/<name>/SKILL.md` again.
- **aeon tags:** in the `aeon` checkout, run
  `git fetch -q origin 'refs/tags/archive/*:refs/tags/archive/*'` before your first reply. The
  setup script cannot fetch them, because the build has no GitHub login, and
  `mise run layout:check` fails without them.
- **Shallow clones:** the cloud can clone a repo with a short history. Before you merge
  `origin/main` in a checkout where `git rev-parse --is-shallow-repository` prints `true`, run
  `git fetch -q --unshallow origin`. Without the full history, the merge stops with
  "refusing to merge unrelated histories".
- **Branch after a merge:** the cloud gives the session one branch name and does not accept a
  force push. After a merge, the **Push** rule of `user/AGENTS.md` applies also to that branch.
- **Briefs for a new session:** save the brief in the session scratchpad, not in a different
  folder of `$TMPDIR` or in a repo. Then send it to me with `SendUserFile`. A new session runs in
  a new VM and cannot read the files of this session. The app opens only the scratchpad and the
  working directory.
