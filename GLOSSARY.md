# Skills

First-party agent skills and the user-wide instructions of one **Owner**. The skills let agents
build, review and merge work that the **Owner** approves.

## Persons

**Owner**:
The person who sets the rules and approves the work of the agents.
_Avoid_: user, human, me (for this person)

**User**:
A person who uses the software that the agents build.
_Avoid_: end user

## Checks

**Check command**:
The command that a repository names as the one that must be green before a push or a PR.
_Avoid_: gate command

**Gate**:
One automated check of a repository, such as a format, a lint or a test step. The **Check
command**, a hook or a CI workflow runs it.

**Gate file**:
A file, or a part of a file, that the repository names as a gate file. The **Owner** approves
each edit to it, as for **Weaker verification**. In an **Agent loop**, the **Repo profile** lists
the **Gate files**. The test-edit **Grant** of the **Kickoff** lets the **Writer** and the fixers
relax an assertion when ticket text that the **Owner** wrote or approved asks for it.
_Avoid_: protected file

**Weaker verification**:
An edit after which the checks can catch less, or a commit or a push that skips a hook. Examples
are a deleted or skipped test, a relaxed assertion, a check that is turned off or narrowed, and a
wider exception. Only the **Owner** approves its exact final diff. In a review, the **Reviewer** says
for each edit of an existing test if it is **Weaker verification**.
`user/AGENTS.md` ("Checks") gives the rule.

**Protected path**:
A path from the fixed list of the `settle` skill that a fixer must not change. This list and the
**Gate files** of a repository are not the same set.

## Pull requests

**Stack**:
A chain of PRs in which each PR has the PR below it as its base.
_Avoid_: PR chain, PR train

**Layer**:
One PR of a **Stack**, with its branch.

**Linked stack**:
A **Stack** that GitHub holds as one unit, so that one command merges all of it.

**Merge up**:
To bring the branch of each lower **Layer** of a **Stack** into each **Layer** above it, from the
bottom up. A merge does it, also in a **Linked stack**; a rebase does it only when the owner wants a
linear history.
_Avoid_: merge upward

**Pin**:
To wait until GitHub reports the commit of a branch on origin as the head of its PR, then record
that commit. The next review or fix names that commit. `skills/settle/SKILL.md` ("Pin") gives the
rule.

**Catch-up**:
One or more merges of the default branch into a PR that is not in a **Stack**. A **Catch-up**
adds no change of its own and keeps each file of the PR as the last reviewed head has it.

**Settled**:
The state of a PR or a **Stack** in which the last review of each PR reports no Critical and no
Important **Finding**. That review names the current head of the PR, or a head that the current
head is a **Catch-up** of. `skills/settle/SKILL.md` ("2. Loop") gives the rule.

**Header**:
The first line of the PR comment of a `settle` subagent. It names the kind of pass, the head and
the run id, and gives the counts that the pass reports.

**Scaffold stack**:
One language toolchain that a `scaffold-<stack>` skill makes a new project for.

**Finding**:
One problem that a **Reviewer** reports, at one of three levels: Critical, Important or Minor.
The brief of the skill that starts the **Reviewer** gives the levels: `skills/frontier/SKILL.md`
(step 5) or `skills/settle/PROMPTS.md` ("Shared rules").

## Tickets

**Ticket**:
An issue or a `.scratch` file in the issue tracker of a repository that holds one unit of work.
_Avoid_: issue (for a ticket of any kind)

**Claim**:
To mark a **Ticket** as taken, so that no other agent starts it.

**Ticket set**:
The group of **Tickets** that one run takes its work from: a `.scratch` folder, a label or a
**Map**.

**Map**:
One issue that holds **Tickets** as its children. A **Map** is a kind of **Ticket set**, not a
**Ticket**.

**Ready ticket**:
A **Ticket** that is ready for an agent, has no open blocker and has no **Claim**.

**Frontier ticket**:
The next **Ready ticket** of a **Ticket set**, as the fetch of the tracker doc gives it.

## Agent loop

**Agent loop**:
An unattended run that merges the **Tickets** of one **Ticket set**, one at a time, inside the
limits that the **Owner** agrees before it starts.

**Kickoff**:
The text that the **Owner** agrees before an **Agent loop** starts: its goal and limits, its
**Grants**, its **Reserved items** and its start state.

**Grant**:
An action that the **Kickoff** lets the agents of an **Agent loop** do with no question to the
**Owner**. It is the opposite of a **Reserved item**.

**Reserved item**:
An action that the **Kickoff** keeps for the **Owner**, such as a change to a **Gate file** of
the **Repo profile** or a new dependency.

**Repo profile**:
The facts of one repository that the **Coordinator** records before the **Kickoff**, such as the
**Check command**, the **Gate files** and the tracker doc.

**Needs you queue**:
The list in the log of an **Agent loop** that holds each question for the **Owner**, with the
exact diff of each **Reserved item**.
_Avoid_: queue (alone), owner queue

**Routine question**:
A question that an agent of the **Agent loop** decides alone and records on the **Ticket** or PR,
such as scope, size, wording or order.
_Avoid_: minor question

**Coordinator**:
The agent that runs an **Agent loop** or a **Rush**. In an **Agent loop**, it gives each
**Ticket** to one **Writer** and keeps the log, but it writes no code.

**Park**:
To stop a **Ticket** at its step, so that it can continue later. `skills/agent-loop/SKILL.md`
gives the causes.
_Avoid_: pause, hold

**Fail**:
To end a **Ticket** that the **Agent loop** cannot finish. The causes are a **Finding**
above Minor that stays open after the last review round, two time-outs, and a check that stays red
after two fix attempts.

**Ticket cost**:
The part of the usage, in percent, that the **Agent loop** expects one **Ticket** to take. It
comes from a clean **Ticket** of the same area in the logs of earlier loops, else from the largest
clean **Ticket**, or is 1.5 when no log has one.
`skills/agent-loop/SKILL.md` ("Start" step 3) gives the rule.

**Start limit**:
The usage percent in the **Kickoff** at which the **Agent loop** starts no more **Tickets**. The
**Ticket cost** tells the loop if a **Ticket** fits below it.

**Park limit**:
The usage percent in the **Kickoff** at which the **Agent loop** parks each **Ticket** in
progress.

**Rush**:
A throwaway build of the ready **Tickets** of one **Ticket set** by a cheap **Child session**, on a
branch that never merges. Its product is a log of each decision and each gap in the tickets and
the spec. `rush-build` runs one.

**Retro**:
A review of session transcripts that finds the usage that problems spent, such as tool errors and
repeated reads, and proposes at most 2 fixes to the agent setup. `retro-lean` runs one for a
session, and the **Agent loop** runs one after 4 and after 8 merged tickets.

**Retro ticket**:
A **Ticket** that a **Retro** makes to remove such a problem. The scope line of the **Kickoff**
template tells: "Retro tickets do not count".

## Agent roles

**Brief**:
The text that starts an agent or a session for one task. The `agent-loop` writer template and
the `settle` subagent prompts are briefs.

**Handoff**:
A **Brief** that gives a task in progress, with its state, to the next session.

**Child session**:
A separate session, not a subagent, that another session starts with a **Brief**.

**Reader**:
An agent that changes no code. It can review, write a ticket or examine a transcript.
_Avoid_: read-only agent

**Writer**:
An agent that changes code. The **Agent loop** agent for one **Ticket** and the `settle` fixer
are writers.

**Reviewer**:
An agent that reviews a diff or a screen and reports findings. A **Reviewer** can
be a **Reader**.

## Code

**Seam**:
The place where the interface of a module is, and where a test examines behavior from outside.
The line between two **Layers** is a cut, not a **Seam**.
