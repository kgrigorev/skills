# Subagents and workflows

- **Model:** use Sonnet for a subagent that audits docs, checks facts or makes mechanical edits. Keep the session model for design, and for code where a mistake is expensive.
- **Effort:** give `low` to a subagent whose result a deterministic check verifies, such as a
  format run or a mechanical edit with a test. Give no effort level to all other subagents.
- **Before a workflow:** tell me the agent count and the model of each stage before a workflow of more than 8 agents starts.
- **Writers outside the session's repo:** a subagent that edits a repo that is not the session's project gets no hooks of that repo. Name the format and check commands of that repo in its brief.
