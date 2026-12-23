# GitHub

Commands for [`SKILL.md`](SKILL.md) and [`STACKS.md`](STACKS.md) on GitHub, with the `gh` CLI.
The commands use `gh api` REST calls, because some harnesses refuse GitHub GraphQL. `gh stack`,
`gh pr`, `gh repo view`, `gh api graphql`, `scripts/land-squash-stack` and `scripts/prune-merged`
use GraphQL. If the harness refuses GraphQL, continue with the REST calls and do not wait for the
owner. In your report, tell the owner which data you could not see and which steps you could not
do.

**Merge without GraphQL.** When the harness refuses GraphQL, merge a lone PR with "Merge a PR",
pinned to the head whose checks you read, with no stack query. A lone PR is based on the default
branch, and no open PR is based on its head ("PRs based on a branch" in "Open and update" prints
`[]`). Stop before the merge, so that the owner merges, in these cases:

- Two PRs or more: `gh stack merge` and `scripts/land-squash-stack` use GraphQL.
- A branch with a merge queue, or one that "Merge queue" cannot clear without GraphQL: the queue
  poll uses GraphQL.

At the stop, give the owner for each PR the head sha whose checks you read and the exact merge
command: for a lone PR, the command of "Merge a PR" with that sha and the method that "Merge
settings" chooses; on a branch with a merge queue, or one not cleared, the `gh pr merge` command of
"Merge queue" with `--match-head-commit <sha>`, and the queue query; for a stack, the commands of
"Merge a stack" with the method flag, and its stack query, which the owner runs first to select the
command.

## Open and update

- **Default branch:** `gh api 'repos/{owner}/{repo}' -q .default_branch`.
- **Template:** `.github/pull_request_template.md`, or a file in `.github/PULL_REQUEST_TEMPLATE/`.
- **Title rule:** a CI job that checks PR titles, in `.github/workflows/`.
- **Create:** push the branch (`git push -u origin HEAD`). Write the title and the body to files.
  Then open the PR and assign it to yourself. The second command prints the PR's URL:

  ```sh
  n=$(gh api 'repos/{owner}/{repo}/pulls' -f "title=$(cat <title file>)" -f head=<branch> \
    -f base=<base> -F body=@<body file> -q .number)
  gh api "repos/{owner}/{repo}/issues/$n/assignees" -f "assignees[]=$(gh api user -q .login)" \
    -q .html_url
  ```

- **Edit:** write the title and the body to files, then run:

  ```sh
  gh api -X PATCH 'repos/{owner}/{repo}/pulls/<number>' -f "title=$(cat <title file>)" \
    -F body=@<body file>
  ```

- **PRs based on a branch:** `gh api 'repos/{owner}/{repo}/pulls?state=open&base=<branch>'`.

## Merge settings

The methods the repo allows:

```sh
gh api 'repos/{owner}/{repo}' \
  --jq '{allow_squash_merge, allow_merge_commit, allow_rebase_merge}'
```

When the repo allows more than one, use the method its `AGENTS.md` or contributing guide names;
when none does, ask the owner.

The commit message settings:

```sh
gh api 'repos/{owner}/{repo}' \
  --jq '{squash_merge_commit_title, squash_merge_commit_message, merge_commit_title, merge_commit_message}'
```

A `*_message` of `BLANK` for the method you use is the repo's own choice: leave the message to
GitHub. Any other value, or `null` (the token cannot read the settings), means you pass it.

## Checks and reviews

The rules of the PR's base branch set the required checks and reviews. Read the rulesets with
`gh api 'repos/{owner}/{repo}/rules/branches/<base>'`, and the classic branch protection:

```sh
gh api "repos/{owner}/{repo}/branches/<base>/protection"
```

A `404` whose response says `Branch not protected` means no classic rule applies; a different
`404` or a `403` can mean the token cannot read the settings, so ask the owner.

The required checks are the contexts in `required_status_checks` of the two reads. Read the check
runs on the PR's head sha (`gh api 'repos/{owner}/{repo}/pulls/<n>' -q .head.sha`):

```sh
gh api --paginate 'repos/{owner}/{repo}/commits/<head>/check-runs?per_page=100' \
  --jq '.check_runs[] | {id, name, status, conclusion}'
```

Read again until each required run is `completed`. A run passes with the `conclusion` `success`,
`neutral` or `skipped`. A context can also be a commit status: read the newest one of each context
with `gh api 'repos/{owner}/{repo}/commits/<head>/status' --jq '.statuses[]'`, not the top-level
`state`. A required context with neither a run nor a status is pending: read again until one
appears.

If a check finishes in a few seconds with an annotation starting `The job was not started`, it
never ran; report it as blocked, not as a test failure. Read the annotations of a run with its
`id`: `gh api repos/{owner}/{repo}/check-runs/<id>/annotations`. Done when every required check
passes; report a not-started check as blocked, never as a pass or test failure. A `completed` run
with another conclusion failed: stop and report it.

The required approvals are the highest `required_approving_review_count` of a `pull_request` rule
and of the classic `required_pull_request_reviews`. Read the reviews:

```sh
gh api --paginate 'repos/{owner}/{repo}/pulls/<n>/reviews?per_page=100' \
  --jq '.[] | {user: .user.login, state}'
```

For each reviewer, the last review whose `state` is `APPROVED`, `CHANGES_REQUESTED` or `DISMISSED`
counts. Code-owner and last-push approvals show only in GitHub's merge refusal, which is the last
review gate. Done when no counted review is `CHANGES_REQUESTED` and the `APPROVED` ones reach the
required approvals.

## Merge a PR

The state read prints whether the PR is merged and, once it is, its merge commit. For an open PR,
`merge_commit_sha` names GitHub's test merge, not a landed commit:

```sh
gh api 'repos/{owner}/{repo}/pulls/<number>' --jq '{merged, merge_commit_sha}'
```

Pass the method that "Merge settings" chooses as `merge_method`. For a squash merge, pass the PR's
title as the subject and its body as the message. GitHub takes
`commit_title` verbatim, so add the PR number yourself. The Claude Code cloud adds a footer to each
PR body: a `---` line, then a line that names the tool.
[`scripts/strip-cloud-footer`](scripts/strip-cloud-footer) removes the footer, because a commit
message must not credit a tool. When a footer stays in the body, it exits 1 and the merge does not
start. `<head>` is the head sha whose checks you read, so GitHub merges only that head:

```sh
pr='repos/{owner}/{repo}/pulls/<number>'
msg=$(gh api "$pr" -q .body | perl <this-skill-dir>/scripts/strip-cloud-footer) &&
  gh api -X PUT "$pr/merge" -f merge_method=squash -f sha=<head> \
    -f "commit_title=$(gh api "$pr" -q '"\(.title) (#\(.number))"')" \
    -f "commit_message=$msg"
```

For a merge commit, use `merge_method=merge` with `commit_message` only, so GitHub keeps its
`Merge pull request #<number>...` title; add `commit_title` as above only when
`merge_commit_title` is `PR_TITLE`. When the message is left to GitHub (`BLANK`), and for a rebase
merge, which takes no message, pass neither `commit_title` nor `commit_message`. On a branch with a
merge queue, follow "Merge queue". Done when the state read prints `merged` as `true`.

## Merge queue

A branch has a merge queue when a ruleset on it holds a `merge_queue` rule. This command prints the
rule, and its `parameters.merge_method` is the queue's method:

```sh
gh api 'repos/{owner}/{repo}/rules/branches/<default branch>' \
  --jq '[.[] | select(.type == "merge_queue")] | first // empty'
```

Classic branch protection can also require a merge queue, and neither its REST read nor the rules
read shows that setting. Thus, when the command prints nothing and the classic protection read of
"Checks and reviews" does not answer `Branch not protected`, the branch has a queue when this query
returns a value; its `mergeMethod` is the queue's method:

```sh
gh api graphql -F owner='{owner}' -F name='{repo}' -F branch='<default branch>' \
  -f query='query($owner:String!,$name:String!,$branch:String!){repository(owner:$owner,name:$name){mergeQueue(branch:$branch){configuration{mergeMethod}}}}' \
  --jq .data.repository.mergeQueue
```

The queue sets the method and the merge commit's message. A `squash_merge_commit_message` of
`PR_BODY` puts the cloud footer of a squashed PR on the default branch.
`gh pr merge <number> --match-head-commit <head>`
only adds the PR to the queue, and fails when the repo does not allow auto-merge; then add it with
`gh api -X PUT 'repos/{owner}/{repo}/pulls/<number>/merge-async'`. That is the one fallback
endpoint. Either way the merge lands later: poll this query until `state` says `MERGED` before
you move the next PR or delete a branch.

```sh
gh api graphql -F owner='{owner}' -F name='{repo}' -F number=<number> \
  -f query='query($owner:String!,$name:String!,$number:Int!){repository(owner:$owner,name:$name){pullRequest(number:$number){state isInMergeQueue autoMergeRequest{enabledAt}}}}' \
  --jq .data.repository.pullRequest
```

When `state` stays `OPEN` with `isInMergeQueue` `false` and `autoMergeRequest` `null` across a
few polls, the queue rejected or dropped the PR: stop and report to the owner. Deleting a PR's
branch before it merges closes the PR.

## Build a stack

Build with `gh stack` whenever `gh extension list` shows it (GitHub then shows the PRs as one
stack and merges them in one step). Start the stack with `printf 'n\n' | gh stack init <first branch>`, which bases it on the default branch, and commit the first layer (`gh stack init` prompts on `rerere.enabled` when unset; piping `n` keeps it non-interactive and leaves git config alone). For each further layer, `gh stack add <branch>` creates the branch on top and checks it out; commit that layer there. Then run `gh stack submit --open`. To adopt branches you already have, list them bottom to top: `printf 'n\n' | gh stack init <b1> <b2> <b3>`. After a lower layer changes, merge it into each branch above as
in STACKS.md "Build a stack": GitHub keeps the stack linked. When the owner wants a linear history,
update the stack with `gh stack rebase`, then `gh stack submit` instead. Both rewrite pushed
branches, so ask the owner first.

`gh stack submit` without a terminal uses generated titles, leaves new PRs as drafts unless you
pass `--open`, and assigns no one. Fix each PR with
`gh pr edit <number> --add-assignee @me --title "<title>" --body-file -`; a layer's number is
`gh pr view <branch> --json number -q .number`.

To insert a layer between two PRs of a stack GitHub has linked, unlink the stack, move the PR
above, and link it again. `gh stack modify` is an interactive TUI only, and `gh stack submit`
cannot change a base inside a linked stack (it warns "cannot update while stacked").

1. Check every layer with the query in "Merge queue": `state` is `OPEN`, `isInMergeQueue` is
   `false` and `autoMergeRequest` is `null`. `gh stack link` refuses any other PR, so the stack
   would stay unlinked: when a layer fails the check, stop and report to the owner.
2. Cut the new branch from the layer below and commit the layer there. Merge it into each branch
   above, bottom up, so nothing is force-pushed, then push every changed branch.
3. Read the stack number from the bottom PR with the query in "Merge a stack", then run
   `gh stack unstack <stack number>`.
4. Run `gh stack link <PR or branch> ...` with every layer, bottom to top, and add
   `--base <bottom PR's base>` when that base is not the default branch. `link` sets each PR's
   base to the branch below it and opens a draft PR for a branch that has none. Fix that PR's
   title, body and assignee as above, then mark only that PR ready with `gh pr ready <number>`
   (`--open` on `link` marks every draft layer ready). In the body of the PR directly above the
   new layer, point any mention of the PR below at the new PR. When `link` fails, run it again
   with the old layers, bottom to top, to restore the old stack. Then report to the owner, naming
   the new layer's PR if `link` opened one, and the branches above that now hold the new layer's
   commits.
5. Restore local tracking: `printf 'n\n' | gh stack init <b1> <b2> ...`, bottom to top, with the same `--base`.
   It checks out the top branch, so start with a clean tree. When it says a branch already exists
   in a stack, check out a branch of that stack, run `gh stack unstack --local`, then `init` again.

Done when the stack query prints the same number for every layer's PR, each PR's
`baseRefName` is the branch below it, the new PR is ready with its title, body and assignee, and
`gh stack view --short` (or `--json`; bare `gh stack view` opens an interactive view and hangs without a terminal) lists every layer in order.

Without `gh stack`: cut each branch from the one below and open its PR with
`base=<branch below>`. After changing a lower layer, merge it into each branch above as in
STACKS.md "Build a stack".

## Merge a stack

Before the first merge, fetch and note the shas of `origin/<default>` and `origin/<top>` for the
done check below.

Read whether GitHub has linked the PRs before choosing a command. A bare number passed to
`gh stack merge` is a stack number first and a pull request number second, so read the stack
number from the bottom PR:

```sh
gh api graphql -F owner='{owner}' -F name='{repo}' -F number=<bottom PR> \
  -f query='query($owner:String!,$name:String!,$number:Int!){repository(owner:$owner,name:$name){pullRequest(number:$number){stack{number}}}}' \
  --jq '.data.repository.pullRequest.stack.number // empty'
```

When that prints a number, merge the whole stack from this clone. Pass the flag of the method
that "Merge settings" chooses: `--squash`, `--merge`, or `--rebase`. When you ask the owner to
approve the merge, name that flag.

```sh
gh stack merge <stack number> --yes <--squash|--merge|--rebase>
```

The command carries the stack number, so it runs from the default branch and from a detached
HEAD. `gh stack merge` takes no commit message, so the repo's commit message settings write it.
A `squash_merge_commit_message` of `PR_BODY` puts the cloud footer on the default branch.
On a branch with a merge queue the PRs join the queue. GitHub runs its rules when the merge
runs, and a linked stack cannot bypass them.

For a not-started check, follow "Checks and reviews" above.
The local check on the top branch's tree is the evidence.
Required status checks still block `gh stack merge`. When the owner says to merge without CI,
unlink the stack with `gh stack unstack <stack number>` and land it with
`scripts/land-squash-stack --admin-if-unstarted` ("Without merge commits" below). This changes no
branch protection. Only when the repo allows no squash merges or refuses `--admin`, clear the
required checks instead. That is a branch-protection change: name each context you remove, put
the command that restores those contexts in the report to the owner, and leave every other
protection setting as it was.

`scripts/land-squash-stack` stops when the bottom PR is in a linked stack and prints the
`gh stack merge` command. Run that command with the method flag from above, or see above when the
checks never start.

Done when every PR's state is `MERGED` and the default branch holds exactly its old tip merged
with the top branch: with the two shas noted before the first merge, these two commands print the
same hash:

```sh
git fetch origin
git merge-tree --write-tree <old default sha> <top sha>
git rev-parse "origin/<default>^{tree}"
```

When `merge-tree` exits 1, it found a conflict and the check cannot decide: report that to the
owner.

If a required check was removed, the report to the owner names each context and the restore
command.

When the query prints nothing, GitHub has not linked the PRs. Merge that stack from the bottom
up, one PR at a time, the top one included.

**With merge commits allowed**, for each layer:

1. Merge it with a merge commit as in "Merge a PR". The PR above already holds the lower
   commits, so once they land its diff shrinks to its own commits with no rewrite.
2. Point the next PR at the default branch with
   `gh api -X PATCH 'repos/{owner}/{repo}/pulls/<next>' -f base=<default branch>`.
   Only then delete the merged branch, with `git push origin --delete <branch>`, unless the repo
   deleted it on merge or open PRs are based on it. Move the PR yourself rather than rely on
   GitHub's retarget; without the move, the next PR merges into the old branch.
3. Wait for the next PR's checks as in "Checks and reviews", then repeat with it.

**Without merge commits**, land the stack with
[`scripts/land-squash-stack`](scripts/land-squash-stack), lowest PR first, from a clone whose
`origin` holds the PR branches. Run it with `--dry-run` first, then for real in the background:
it waits on each layer's checks, up to an hour each.

```sh
sh <this-skill-dir>/scripts/land-squash-stack --dry-run <pr1> <pr2> <pr3>
sh <this-skill-dir>/scripts/land-squash-stack <pr1> <pr2> <pr3>
```

After each squash it merges the default branch into the next branch with `-s ours`, which
changes no file, so the next diff shrinks to its own commits without a force-push. Before
anything lands it checks that every PR is open and ready, is based on the branch of the PR listed
below it, and holds that PR's head; a fix that was never merged up fails this check. When it
stops, for example because the default branch moved during the run, it says what to fix and
prints the command that continues the run. It squashes with the PR's title and its body without
the cloud footer, or leaves the message to GitHub when `squash_merge_commit_message` is `BLANK`.
When a footer stays in the body, it stops before that squash.
When a check fails, the stop line includes each failing check run's annotation. When every
failing run has annotations and all of them say the job was not started, it stops and says the
checks never started. The local check on the PR's head is the evidence.

Pass `--admin-if-unstarted` when the checks never started (no Actions minutes left, for example),
the local check passed on each PR's head, and the owner said to merge without CI. The script then
squashes each such PR with `gh pr merge --admin` once two reads of its checks, one poll interval
apart, agree; a check that registers later than that is not seen. It never clears a real failure: a check that ran and failed,
or a failing commit status, still stops it, and so does a required review or requested changes.
`--admin` also skips every other rule on the default branch, so before anything lands the flag
stops on any ruleset rule or branch protection setting that is on, except these:

- Rulesets: the rule types `required_status_checks`, `creation`, `deletion`, `non_fast_forward`,
  `required_linear_history` and `required_signatures`. In a `pull_request` rule, the review
  parameters `required_approving_review_count`, `require_code_owner_review`,
  `required_reviewers`, `require_last_push_approval`,
  `require_extra_approval_for_unattributed_changes`, `dismiss_stale_reviews_on_push` and
  `dismissal_restriction`, and `allowed_merge_methods` when it lists `squash`.
- Classic branch protection: `required_status_checks`, `required_pull_request_reviews`,
  `enforce_admins`, `allow_force_pushes`, `allow_deletions`, `block_creations`,
  `required_linear_history`, `required_signatures` and `allow_fork_syncing`.

The `To continue` command keeps the flag.

**On a branch with a merge queue**, `land-squash-stack` refuses to run. With `SQUASH`, before
adding the first PR, run `git fetch origin` and check that every branch in the stack holds the
tip of the one below it (`git merge-base --is-ancestor origin/<lower> origin/<upper>`); merge up any
missing commits first. For each layer, record `<head>` (`git rev-parse origin/<branch>`),
add the PR as in "Merge queue", and wait until it says `MERGED` before you move the next PR as in
step 2 above. With a queue method of `MERGE`, wait for `<next>`'s checks and repeat. With
`SQUASH`, run `git fetch origin` and check out `<next branch>` at `origin/<next branch>` before
you add `<next>`: if `git rev-parse origin/<default branch>^{tree} <head>^{tree}` prints one value
twice, run `git merge -s ours --no-edit origin/<default branch>` and push; else if `<squash
commit>^{tree}` (`gh api 'repos/{owner}/{repo}/pulls/<merged>' -q .merge_commit_sha`) equals
`<head>^{tree}`, run `git merge -s ours --no-edit <squash commit>` then
`git merge --no-edit origin/<default branch>`, merge up and push; else run
`git merge --no-edit origin/<default branch>`, resolve, merge up and push. Wait for `<next>`'s
checks, then repeat. With `REBASE`, the next PR conflicts with the rewritten commits: tell the
owner, and rebase the rest of the chain only on their OK, since it needs a force-push.

For a stack GitHub has not linked, done when
`gh api 'repos/{owner}/{repo}/pulls/<number>' -q .merged` prints `true` for each PR.
