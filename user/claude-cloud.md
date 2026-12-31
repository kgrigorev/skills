# Cloud sessions

- **Skill update:** when `CLAUDE_CODE_REMOTE` is `true`, before your first reply and before your
  first Skill call, run
  `old=$(git -C /root/src/skills rev-parse HEAD) && git -C /root/src/skills pull -q --ff-only && { /root/src/skills/user/install; s=$?; git -C /root/src/skills diff --name-only "$old" HEAD -- skills user/global-skills; [ "$s" -eq 0 ]; }`.
  The diff runs also when `user/install` gives an error, and the command then gives the exit
  status of `user/install`. If the command gives an error, give it to me in one line and continue
  with the task. The cloud VM starts from a snapshot. The cloud makes a new snapshot when the setup
  script or the allowed hosts change, or after about two days. A new session loads the instructions
  from the clone of the snapshot, before its pull. Thus, changed instructions apply only after the
  cloud makes a new snapshot. The Skill tool can give the previous text of a skill that the pull
  changed. Thus, before you follow a skill, look for its folder in the output of the command. If it
  is there, read `~/.claude/skills/<folder name>/SKILL.md`. If `user/global-skills` is in the
  output, do this also for each skill that it names.
- **GitHub:** `gh issue`, `gh pr` and `gh api graphql` use GraphQL, which the cloud refuses with a
  403. Use `gh api` REST calls, also where a doc or a skill names one of them; `GITHUB.md` of the
  `pull-request` skill has the calls for PRs. Where a skill or a doc writes `{owner}/{repo}`, write
  the literal names: `gh` fills them from the current folder, so in a session with several repos a
  comment can reach the same number in a different repo with no error. For the same reason, run
  `git` and the scripts of a skill in a checkout of the PR's repo. Mark a draft PR as ready with
  `gh api -X POST repos/<owner>/<repo>/pulls/<n>/ccr/ready_for_review`. Claim an issue with
  `gh api -X POST repos/<owner>/<repo>/issues/<n>/assignees -f "assignees[]=<login>"`. To find an
  open PR that closes issue `<n>`, list `repos/<owner>/<repo>/pulls?state=open&per_page=100` and
  select the PRs whose body has a closing keyword followed by `#<n>`. This reads at most 100 open
  PRs. Do not use the search API, because it can miss such a PR.
- **aeon tags:** in the `aeon` checkout, run
  `git fetch -q origin 'refs/tags/archive/*:refs/tags/archive/*'` before your first reply. The
  setup script cannot fetch them, because the build has no GitHub login, and
  `mise run layout:check` fails without them.
- **Shallow clones:** the cloud can clone a repo with a short history. Before you merge
  `origin/main` or push in a checkout where `git rev-parse --is-shallow-repository` prints `true`, run
  `git fetch -q --unshallow origin`. Without the full history, the merge stops with
  "refusing to merge unrelated histories", and the pre-push gate of aeon can find no merge base.
- **Session branch:** the VM holds one session, so do its own work in the main checkout, on the
  session branch, also where a repo or a skill asks for a worktree or a new branch. Open PRs and
  stack layers keep their own branches. The stop hook compares a branch with its remote. Keep the
  base fresh as **Start** of `user/AGENTS.md` says. After a merge, its **Push** rule applies.
- **Push:** the setup script turns on the pre-push hook of each repo, and a hook can run for some
  minutes. Give `git push` a timeout of 10 minutes. After a timeout, read the remote branch before
  you push again. The hook of `skills` refuses a branch name that starts with `claude/`: rename the
  branch before the first push there.
- **Root user:** the session runs as root, and root ignores file permissions. Thus a test that
  expects a refused read or write fails here. When a check fails on such a test, put this prefix
  before the check command and before `git push`, because the pre-push hook runs the check. All
  tests still run, unchanged:
  `setpriv --bounding-set=-dac_override,-dac_read_search --inh-caps=-dac_override,-dac_read_search`.
- **Docker:** no Docker daemon runs at the start of a session, and an idle VM stops and loses its
  running programs. Before each container suite, run `docker version`. When it shows no server, run
  `dockerd -p /var/run/docker.pid` as a background command, because `service docker start` fails on
  a `ulimit` line. The home folder is `/root`, which most images also have. When a suite checks that
  a container cannot see the home folder of the host, give it an empty one:
  `mise exec -- env HOME="$(mktemp -d)" <test command>`. Use a test command without `mise`, such as
  `pnpm ...`, because a second `mise` finds no tools in the empty folder and installs them again.
- **Cleanup:** skip `prune-merged`. It uses GraphQL, and the cloud deletes the VM.
- **Briefs for a new session:** save the brief in the session scratchpad, not in a different
  folder of `$TMPDIR` or in a repo. Then send it to me with `SendUserFile`. A new session runs in
  a new VM and cannot read the files of this session. The app opens only the scratchpad and the
  working directory.
