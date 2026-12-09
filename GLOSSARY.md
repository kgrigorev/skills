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
It runs each **Gate** of the repository.
_Avoid_: gate command

**Gate**:
One automated check that the **Check command** runs, such as a format, a lint or a test step.

**Gate file**:
A file, or a part of a file, that holds a **Gate** or its configuration. An edit that makes
it weaker is **Weaker verification**.
_Avoid_: protected file

**Weaker verification**:
A change that makes a **Gate** weaker, such as an edit to a **Gate file**, a relaxed assertion
or a skipped hook. Only the **Owner** approves its exact diff.

**Protected path**:
A path from the fixed list of the `settle` skill that a fixer must not change. This list and the
**Gate files** of a repository are not the same set.

## Pull requests

**Stack**:
A chain of PRs in which each PR has the PR below it as its base.
_Avoid_: PR chain, PR train

**Settled**:
The state of a PR or a **Stack** when the last review of each PR names its current head and
reports no critical and no important finding.

**Scaffold stack**:
One language toolchain that a `scaffold-<stack>` skill makes a new project for.
_Avoid_: stack (without "scaffold"), language

**Finding**:
One problem that a **Reviewer** reports, at one of three levels. Critical: incorrect behavior,
data loss, a security hole, a broken build or an unmet requirement. Important: a real defect
on an edge or error path, a missing test for new behavior, or a breach of a repository rule.
Minor: naming, style or taste.
_Avoid_: minor (for anything that is not a **Finding**)

## Tickets

**Ticket**:
One unit of work in the issue tracker of a repository: a GitHub issue, a GitLab issue or a
`.scratch` file.
_Avoid_: issue (for a ticket of any kind)

**Claim**:
To mark a **Ticket** as taken, so that no other agent starts it.
_Avoid_: claim (for a statement that an agent must verify)

**Ticket set**:
The group of **Tickets** that one run takes its work from: a `.scratch` folder, a label or a
**Map**.

**Map**:
One issue that holds **Tickets** as its children. A **Map** is a kind of **Ticket set**, not a
**Ticket**.

**Frontier ticket**:
The next **Ticket** of a **Ticket set** that is ready for an agent, has no open blocker and has
no **Claim**.

## Agent loop

**Agent loop**:
An unattended run that merges the **Tickets** of one **Ticket set**, one at a time, inside the
limits that the **Owner** agrees before it starts.

**Kickoff**:
The text that the **Owner** agrees before an **Agent loop** starts: its goal and limits, its
grants, its **Reserved items** and its start state.

**Reserved item**:
An action that the **Kickoff** keeps for the **Owner**, such as any change to a **Gate file**
or a new dependency. It is wider than **Weaker verification**.

**Needs you queue**:
The list in the log of an **Agent loop** that holds each question for the **Owner**, with the
exact diff of each **Reserved item**.
_Avoid_: queue (alone), owner queue

**Routine question**:
A question that the **Coordinator** decides alone and records on the **Ticket** or PR, such as
scope, size, wording or order.
_Avoid_: minor question

**Coordinator**:
The agent that runs an **Agent loop**. It gives each **Ticket** to one **Writer** and keeps the
log, but it writes no code.

**Park**:
To stop a **Ticket** at its step, so that it can continue later. The causes are a reserved
item, a refused command, the park limit of the usage, and a request of the **Owner** to stop.
_Avoid_: pause, hold

**Fail**:
To end a **Ticket** that the **Agent loop** cannot finish: the `settle` pass limit is reached,
two time-outs occur, or the check stays red after two fix attempts.

## Agent roles

**Brief**:
The text that starts an agent or a session for one task. The `agent-loop` writer template and
the `settle` subagent prompts are briefs.
_Avoid_: handoff, prompt (for this text)

**Reader**:
An agent that changes no code. It can review, write a ticket or examine a transcript.
_Avoid_: read-only agent

**Writer**:
An agent that changes code. The **Agent loop** agent for one **Ticket** and the `settle` fixer
are writers.

**Reviewer**:
An agent that reviews a diff or a screen and reports findings. A **Reviewer** can
be a **Reader**.
