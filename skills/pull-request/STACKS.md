# Stacked PRs

A stack is a chain of PRs, each based on the branch below it, and reviewers read them in order.
[`SKILL.md`](SKILL.md) "Open a PR" names the only cases for a stack. The commands for each step are
in the platform file ([`GITHUB.md`](GITHUB.md) or [`GITLAB.md`](GITLAB.md)).

## Budget for a person

This budget is only for a PR that a person reviews. It is the repo's own line counter and size
limit when it names them (in its `AGENTS.md`, its scripts or its CI size job). For what it does not
name, use these: aim for about 200 changed lines and at most about 20 files. A PR may grow to 300
lines to keep one concern whole, and only its own tests take it past 300.

Without a repo counter, count with `git diff --stat -C --diff-filter=d origin/<base>...HEAD`, where
the base is the default branch, or the branch below in a stack: added plus deleted lines, tests
included. Pure deletions (`--diff-filter=d`), moves and copies (`-C`) already count as zero; leave
generated files and lockfiles out with `':!<path>'` pathspecs.

## Cut the layers

When the owner asks for a stack of tickets, each ticket is one layer. When you split one ticket for a
person, use as few layers as the budget allows, because each layer adds a wait between approval and
merge. Parts that do not depend on each other are separate PRs from the default branch. A stack of
more than 5 layers needs the owner's OK before you build it: give the reason, and name it in the
body of the bottom PR.

Each layer builds and passes the checks on its own, and its tests stay with the code they cover.
Cut a ticket only at **natural boundaries**:

- a refactor or preparation step before the feature
- mechanical bulk (moves, copies, generated files), in a layer of its own
- a new module or package and its public interface
- the implementation behind that interface
- a schema, data or config migration
- the wiring or switch that turns the feature on, at the top

Done when every cut is one of these boundaries or the line between two tickets, each layer that a
person reviews is within the budget, and each layer passes the checks on its own.

## Build a stack

Build with the platform file's stack commands. When the repo's PR doc asks for a line naming the
PR below, add it in the format the doc sets.

After changing a lower layer, merge it into each branch above, bottom up, and push: no
force-push, so no owner approval. Rebase instead only when the owner wants a linear history. A
rebase rewrites branches you already pushed, so the next push is a force-push: ask the owner
before it. Some agent harnesses block force-push; then report the commands and let the owner run
them.

Done when every layer has an open PR whose base is the branch below it (the bottom one's is the
default branch), with its title and body written by SKILL.md "Open a PR".

## Merge a stack

A linked GitHub stack uses the one command in [`GITHUB.md`](GITHUB.md) "Merge a stack". In a GitHub
repo without merge commits, link an unlinked stack first, as that section says. The steps below are
for each other stack.

Merge from the bottom up, by the platform file's procedure for the repo's merge method. When the
platform refuses a merge (failing checks, a missing review, a ruleset), report its message. Apart
from a fallback the platform file names, do not retry through another endpoint. Done when the
platform shows each PR as merged.

## Review a stack

Review each PR on its own. A reviewer of one layer, such as a session or subagent given one PR,
pushes fixes only to that PR's branch and leaves merging and new PRs to whoever owns the stack.
Its last reply lists each finding with what it did about it. The stack's owner then merges each
changed branch into the ones above it, bottom up, before the stack lands.
One check suite runs on the machine at a time.
A timeout in a test the change does not touch, while another worktree is running the suite, means run that suite again.
Before the stack merges, review it once as a whole, for problems between PRs only. The range runs
from the merge base with the default branch to the top branch. Leave vendored files out with
`':!<path>'` pathspecs:

```sh
git diff $(git merge-base origin/<default branch> <top>)..<top>
```

Done when every problem the whole-range diff raises is fixed in the layer it belongs to and
merged into the layers above it, and the repo's check command is green on the top branch,
including a test that still expects the previous layer's stub.
