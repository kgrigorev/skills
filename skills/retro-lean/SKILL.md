---
name: retro-lean
description: Review a session and propose at most 2 fixes to the agent setup that will pay off in later sessions, or none.
argument-hint: "[session id or transcript path]"
disable-model-invocation: true
---

# Retro lean

Each fix that a retro proposes costs the owner a PR, and adds a line that every later session
reads. A long list of fixes makes the setup longer, more specific and more rigid. This retro
returns only the fixes that pay for themselves in later sessions: at most 2, and often none.
"Nothing worth changing" is a good result.

The **setup** is what steers an agent: `AGENTS.md` and `CLAUDE.md`, skills, hooks, check scripts,
CI and tools, in the repo or at user scope (the owner's `skills` repo).

## Steps

1. **Read.** `$ARGUMENTS` can name a session id or a transcript file; with none, use the current
   session. Claude Code keeps transcripts in `~/.claude/projects/<folder>/<session id>.jsonl`,
   and those of its subagents in `<session id>/subagents/agent-*.jsonl` in the same folder;
   select with `jq` the user messages, each failed or refused tool call with its result, and the
   name and input of each tool call, grouped by name and input with a count. Done when you have
   read each user message, each failed or refused tool call and each group of tool calls of the
   session and its subagents.
2. **Costs.** List each cost that the session paid, with a quote, a command or a count as
   evidence:
   - the owner corrected the agent, repeated an instruction or undid its work
   - a tool call failed or was refused, or a command ran again after a fix
   - the agent searched long for a file or a fact, or read the same thing more than once
   - a review or a check sent the work back for another pass
   - the agent stated a fact that turned out wrong

   Done when each cost has its evidence.
3. **Filter.** Keep a cost only when its fix passes every test:
   - **Recurs:** a different task in this repo or setup would pay the cost too. A typo, an outage
     or a cost that only this task caused stays out.
   - **General:** the fix names a class of situations, not this file, ticket or command, and it
     leaves room for judgement: it changes nothing in the sessions where the agent did well.
     Prefer, in this order: sharpen or delete a line, fix the cause where every harness and
     human meet it (an error message, a check script), add a line. When a rule already covered
     the cost and the agent missed it, the fix sharpens that rule or turns it into a check, so
     the rule stays in one place.
   - **Small:** one PR of about 100 changed lines or less, with no project status in a doc.
   - **Worth it:** the cost it removes is larger than what the fix adds to each later session's
     context and to what the owner must remember.
   - **Works:** where you can, run the fixed script or command on the case that paid the cost,
     in a copy or as a dry run; keep the fix only when the cost goes away.

   Of the costs that pass, keep the 2 largest and drop the others as **Top 2**. Done when each
   cost is kept or dropped, with the test or **Top 2** that dropped it.
4. **Report.** Line 1 is "Nothing worth changing." or the number of fixes. For each fix, give:
   - **Cost:** what happened and how often, with the evidence
   - **Fix:** the file, and the change in one line
   - **Why it recurs:** the kind of task that would pay the cost again

   Then one `Dropped:` line that names each dropped cost in a few words with the test or **Top 2**
   that dropped it. With 1 or 2 fixes, end with the question which fix to make. Done when the
   report fits one screen.
