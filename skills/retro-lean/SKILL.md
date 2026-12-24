---
name: retro-lean
description: At most once a week, review a session and propose at most 2 fixes that do not make the agent setup longer.
argument-hint: "[session id or transcript path]"
disable-model-invocation: true
---

# Retro lean

Each fix costs the owner a PR and makes the setup more rigid. So this retro returns only the
fixes that pay for themselves in later sessions: at most 2, and often none.

The **setup** is what steers an agent: `AGENTS.md` and `CLAUDE.md`, skills, hooks, check scripts,
CI and tools, in the repo or at user scope (the owner's `skills` repo).

## Steps

1. **Due.** One retro a week is the limit, over all repos. List the runs of the last 6 days on this
   machine, so that the same weekday always works:

   ```sh
   find ~/.claude/projects -name '*.jsonl' -mtime -7 -exec grep -hF '<command-name>/retro-lean<' {} + |
     jq -r 'select(.type == "user" and .timestamp > (now - 518400 | todate))
       | select(.message.content | type == "string" and startswith("<command-"))
       | .timestamp + " " + .sessionId' | sort -u
   ```

   Leave out this run and each run that stopped at this step. When one remains, tell the owner its
   local date and that the next is due a week after it, and stop, unless the owner asked to run it
   anyway. Done when none remains or the owner asked for it.
2. **Read.** `$ARGUMENTS` can name a session id or a transcript file; with none, use the current
   session. Claude Code keeps transcripts in `~/.claude/projects/<folder>/<session id>.jsonl`,
   and those of its subagents in `<session id>/subagents/agent-*.jsonl` in the same folder;
   select with `jq` the user messages (also those sent mid-turn: `attachment` entries of type
   `queued_command` with the origin kind `human`), each failed or refused tool call with its
   result, and the name and input of each tool call, grouped by name and input with a count. Done
   when you have read each of these for the session and its subagents.
3. **Costs.** List each cost that the session paid, with a quote, a command or a count as
   evidence:
   - the owner corrected the agent, repeated an instruction or undid its work
   - a tool call failed or was refused, or a command ran again after a fix
   - the agent searched long for a file or a fact, or read the same thing more than once
   - a review or a check sent the work back for another pass
   - the agent stated a fact that turned out wrong

   Done when each cost has its evidence.
4. **Filter.** Keep a cost only when its fix passes every test:
   - **Recurs:** a different task in this repo or setup would pay the cost too. A typo, an outage
     or a cost that only this task caused stays out.
   - **General:** the fix names a class of situations, not this file, ticket or command, and it
     leaves room for judgement: it changes nothing in the sessions where the agent did well.
     Prefer, in this order: sharpen or delete a line, fix the cause where every harness and
     human meet it (an error message, a check script), replace a line. When a rule already covered
     the cost and the agent missed it, the fix sharpens that rule or turns it into a check.
   - **Small:** one PR of about 100 changed lines or less, with no project status in a doc.
   - **Balanced:** in the text that agents read, the fix adds no more words than it removes
     (`wc -w`). When the change itself adds words, make room with a rule that nobody needs, in the
     same file or in one that at least the same sessions load. Show the evidence: a check enforces
     the rule, another place states it, or its subject is gone. A rule about safety or approval
     never makes room. With no such rule, drop the fix. A new check or hook also removes the rule
     that it enforces.
   - **Worth it:** the cost it removes is larger than the PR and what the owner must remember.
   - **Works:** where you can, run the fixed script or command on the case that paid the cost,
     in a copy or as a dry run; keep the fix only when the cost goes away.

   Of the costs that pass, keep the 2 largest and drop the others as **Top 2**. Done when each
   cost is kept or dropped, with the test or **Top 2** that dropped it.
5. **Report.** Line 1 is "Nothing worth changing." or the number of fixes. For each fix, give:
   - **Cost:** what happened and how often, with the evidence
   - **Fix:** the file, the change in one line, the text it removes and why, and both word counts
   - **Why it recurs:** the kind of task that would pay the cost again

   Then one `Dropped:` line that names each dropped cost in a few words with the test or **Top 2**
   that dropped it. With 1 or 2 fixes, end with the question which fix to make. Done when the
   report fits one screen.
