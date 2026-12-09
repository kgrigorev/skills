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
A file, or a part of a file, that holds a **Gate** or its configuration. Only the **Owner**
approves an edit that makes it weaker.
_Avoid_: protected file

**Protected path**:
A path from the fixed list of the `settle` skill that a fixer must not change. This list and the
**Gate files** of a repository are not the same set.

## Pull requests

**Stack**:
A chain of PRs in which each PR has the PR below it as its base.
_Avoid_: PR chain, PR train

**Scaffold stack**:
One language toolchain that a `scaffold-<stack>` skill makes a new project for.
_Avoid_: stack (without "scaffold"), language

## Tickets

**Ticket**:
One unit of work in the issue tracker of a repository: a GitHub issue, a GitLab issue or a
`.scratch` file.
_Avoid_: issue (for a ticket of any kind)

**Claim**:
To mark a **Ticket** as taken, so that no other agent starts it.
_Avoid_: claim (for a statement that an agent must verify)

## Agent roles

**Brief**:
The text that starts an agent or a session for one task. The `agent-loop` writer template and
the `settle` subagent prompts are briefs.
_Avoid_: handoff, prompt (for this text)

**Reader**:
An agent that changes no code. It can review, write a ticket or examine a transcript.
_Avoid_: read-only agent

**Reviewer**:
An agent that reviews a diff or a screen and reports findings. A **Reviewer** can
be a **Reader**.
