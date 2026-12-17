# A model column in the agent-loop log

The Tickets table of the `agent-loop` log has no column for the model and effort of each
writer, and `ticket-fit` does not group its measured cost by model.

## Why this is out of scope

`agent-loop` chooses no model when it starts a writer. Every writer gets the same default, so a
Model column would hold one value on every row. None of the loop logs written so far records a
writer on a model other than the session model.

The column would cost a field on each row of each log and a grouping step in `ticket-fit`, and
it would give `ticket-fit` no new data. The cost of a ticket also covers the coordinator and
every settle subagent, which can run on other models, so one writer-model value would not
describe the cost of the row.

The column becomes useful only after `agent-loop` starts writers on a model chosen per ticket,
for example the model that `ticket-fit` gives. That choice is its own change and comes first.
Reconsider this file when that change lands, or when a loop log holds writers on two models.

## Prior requests

- #235: "agent-loop log: add a model column to the Tickets table"
