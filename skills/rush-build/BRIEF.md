# Rush brief

Fill each `<...>` slot and send the text between the lines as the rush session's first message.
Replace each slot with a checked fact (step 2 of the skill), or delete the line it is on.

---

# Rush build of <ticket set>

You build every ready ticket of `<ticket set>` fast, on a branch that never merges. The code is
thrown away. Your product is the **log** at `<set folder>/rush/log.md`: each decision you made,
and each place where a ticket or the spec was wrong, missing or silent. The coordinator uses the
log to correct the tickets and the spec before the careful build.

**Base:** `<base ref>` at `<sha>`, in your own worktree and branch.
**Branch fate:** when you finish, push this branch once with `git push -u origin HEAD`. Open no
PR. The branch is deleted after the analysis PRs have merged.
**Repo facts:** <hooks and what each enforces; the commit format and its length limit; harness
guards, such as a format hook that runs only after the Write and Edit tools and the worktree shell
rules>.

## Start

1. Read `<repo AGENTS.md and project AGENTS.md>`, `<spec path>` and `<glossary path>`.
2. Check that `git rev-parse HEAD` prints `<sha>`. If it does not, log it under "Kickoff" and
   stop.
3. Commit this brief as `<set folder>/rush/brief.md`, with the subject
   `<type>(<scope>): rush brief`.
4. Run `<install command>`, then `<check command>`. The check must be green before the first
   ticket; if it is red, log it under "Kickoff" and stop.
5. Check each fact this brief states about the repo (check command, inner-loop commands, hooks,
   commit format, harness guards). Log
   each one that is wrong under "Kickoff", with what is true, and go on with what is true.

## Order

Build the tickets in this order. Change the order only when a ticket needs one that comes later;
log the reason as an order gap.

| # | Ticket | Blocked by | Spec |
|---|---|---|---|
| 1 | <id title> | <ids> | <spec.md sections or lines> |

Not built. Log one line per group: not ready (<ids with their status>); blocked by a ticket that
is not ready (<ids>); past this rush's cut (<ids>).

## Each ticket

1. Read the ticket, then each spec section in its `Spec` column, in full: read long files in
   pages with an offset, and record the sections you read.
2. Build its acceptance items. Write and edit files with the Write and Edit tools. After a
   script writes or edits files, run `<format one file>` on each file it changed.
3. Run `<test one package>` and `<lint one module>` until they pass (about <inner-loop time>). Then
   run `<check command>` once (about <check time>). Commit only when it exits 0: `git add <files>`,
   then `git commit -m "<type>(<scope>): rush <id> <title>"`, as separate calls where the repo's
   shell rules require it. A chain with `;` commits on red; use the exit status. Keep the subject
   within the commit-msg hook's limit of <limit> characters, and shorten the title to fit.
4. Red check after two honest fix attempts: commit the part that passes, or restore the files,
   and log the ticket as Built `part` or `none`. Then go to the next ticket.
5. Write the ticket's log entry and commit it, with the subject `<type>(<scope>): rush log <id>`.

## Your choices

- **Blocker:** decide it yourself, with the simplest choice that keeps the ticket's intent. Log it
  and go on. Write questions for the owner into the log; the owner reads them after the rush.
- **Existing test:** when a ticket makes an existing test wrong, change the test and log a `T<n>`
  entry with the old assertion, the new one and the spec line that decides it. Each test edit
  needs its own `T<n>`: also an edit to a helper, a fake, a fixture or an example. The owner
  allows these edits on this branch, because it never merges; the owner's approval of an edit
  that makes a test weaker applies when a PR carries it. Go on without asking.
- **Reviews:** skip the review agents that the repo asks for before a commit. Log each skip once,
  under "Kickoff".
- **Probe:** a free local probe is fine: `<tool> --help`, a dependency's source, a test program.
  Run `<test command that the check skips>` after the tickets that need it (`<ids>`).
  When a probe shows a ticket cannot be built as written, log it and propose a probe ticket.
  Stop each process you started by its process ID, never by a name pattern: other sessions run
  on this machine.
- **Dependency:** add what a ticket needs; log its name and version. The careful build decides.
- **Tickets and spec:** leave `<spec path>`, the tickets, the glossary and the `AGENTS.md` files
  as they are. Log each correction you would make under "Wrong ticket text".

Stop only for: a paid call, a login, an install outside the project, a check that was red before
you started, a red pre-push gate at the final push, or a broken worktree. Log the reason and send
it as your last message. Every hook runs on each commit and push; a hook skip (`--no-verify`, a
skip variable) is the owner's call.

## Log format

Commit IDs and times come from git later; the log has no field for them.

```markdown
# Rush log: <ticket set>

## Kickoff
- <each brief fact that was wrong, and what is true>

## <id> <title>
Built: all | part | none
Spec read: <sections>
### Acceptance items
- done | changed | skipped: <item>: <what you did, or why not>
### Blockers
- B<id>.<n> <the gap, in one line>
  Decision: <what you did>
  Other choice: <the strongest choice you did not make>
  Source: <file:line>
  Cause guess: ticket gap | spec gap | order gap | environment | rush mistake | no gap
### Test edits
- T<id>.<n> <test file:line>: <old assertion> → <new assertion>, because <spec line>
### Wrong ticket text
- W<id>.<n> <quote> → <correction>
### For later tickets
- F<id>.<n> <a fact a later ticket depends on> (Tickets: <later ids>)

## Summary
- Table: ticket, built, blockers, test edits, wrong texts.
- The 5 to 10 blockers that cost the most, and why.
- Work that no ticket covers.
- How to run it: the exact commands, from a clean checkout of this branch.
```

## Done

Done when each ticket of the order table has a log entry, the last commit is green, the Summary
is written, and the branch is pushed. Your last message gives the branch, the counts of tickets
built all, part and none, the count of `T` entries, and the top five blockers.

---
