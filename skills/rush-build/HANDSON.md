# Hands-on run

Use the rush build as its user would, and find what the green check missed.

## Setup

- Build from the rush branch, the way the log's "How to run it" says. A command there that fails
  on a clean checkout is a finding.
- Work in a sandbox outside the main checkout: a temporary directory, a scratch repository, a
  state directory set by the program's environment variable. Leave the owner's real state, keys
  and services as they are.

## Drive it

- **Terminal program:** drive it from a Python `pty` script that sends keys with pauses and
  records the screen, so each run is repeatable.
- **Web page:** drive it with browser tools, and read state with a script that returns a JSON
  snapshot of the page.
- **A real model or service:** ask the owner first, with the number of turns and the expected
  cost. Report the cost after.
- Ask for each access the run needs (a computer-use grant, a browser site) before the run, while
  the owner is present. A permission dialog in an unattended run waits until the owner returns.

## Stories

Make one row per user story of the spec:

| Story | Result | Finding |
|---|---|---|
| <story> | works, part, broken, not reachable, or not tried | `H<n>`, or why not tried |

Also look for work that no ticket owns: layout, scrolling, first start, error text, the second
run.

## Use over time

After the stories, use it as one user for a working week, in one script:

- Build up state: at least ten of its main items. Time each main command at the start and at the
  end; a command that grows slower with each item is a finding.
- If it has a background service, stop the service during a long command, then start it again.
  Look for a command that waits with no output and no end.
- Set it up from zero with only its README and its error text. Count the manual steps.
- Use a second clone or a second user, and make the mistakes a person makes: a wrong flag, the
  wrong directory, the service down.

End with one verdict line: would its user use it each day now, and what stops them.

## Findings

- Reproduce each failure a second way (other input, other driver) before you report it. A finding
  that only one driver shows may be the driver.
- For each finding, check whether the code on the default branch has the same bug. A bug in
  shipped code becomes a ticket or a fix PR, not only an analysis row.
- Give each finding an `H<n>` id, what the user sees, the steps, and the spec line it breaks.

Done when each story has a row, the use-over-time run has its verdict line, and each failure was
reproduced and has an `H<n>` id.
