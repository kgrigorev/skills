# Log

The log is one ticket on the repo's tracker, titled `Agent loop log: <ticket set>, <UTC date>`,
with no labels, and its first comment for loop data. Create it open. Match the whole `<ticket set>`
in the title, regardless of date. More than one open log can match. For `.scratch` tickets, the
log goes on the issue tracker of the repo's code host.

A closed log stays readable: "Start" step 3 of [agent-loop](SKILL.md) reads ticket costs from
earlier logs, open or closed.

Edit the body only when one of its values changes. Each time comes from `date -u`.

## Body

```markdown
## Status

State: <running | waiting for me | stopped: reason>. Now: <tickets and steps>.
For you: <n> items
Done: <m> merged, <p> parked, <f> failed.
Quota: <percent>% (<start>% at the start). Goal: <N> tickets left, with a ticket cost of <sum>% in all.
Last update: <UTC time>. Next wake by <UTC time>.

## Needs you

<Numbered, oldest first: ticket and title, top PR URL, head sha, one question in plain words, what
"yes <ticket>" does, and the diff. For a fetched ticket outside the Goal: ticket and title, its
ticket cost, the next Goal ticket, and what "yes <ticket>" and "no <ticket>" do. Or: None.>

## Done for users

<One line for each merged ticket, newest first: UTC date, ticket, title, PRs, and one or two plain
sentences on what a user can now do, or "No change for users: ...".>

## Tickets

| Ticket | State | Step | PRs | % at claim | % at end |
|---|---|---|---|---|---|
```

A row that ran gets a number in "% at end" when its ticket merges, parks or fails, or when the
loop stops; a skipped row has none. Add "shared" after the number when other work spent from the
same quota while the ticket ran: the owner said so, or a ticket or PR of the owner's account
outside this loop, in any repo, open or closed, had an update in that time. When unsure, add
"shared". A shared row's cost holds that other spend.

A row's **range** runs from its "% at claim" to its "% at end". The range is in one weekly window
when the end is not below the claim; an end below the claim shows a reset between them, and the
range measures nothing. A **measured ticket** is a merged ticket whose merged row has a range in
one window and whose rows have no "shared" mark. [agent-loop](SKILL.md) "Start" step 3 and
[ticket-fit](../ticket-fit/SKILL.md) step 6 (Cost) read ticket costs from measured tickets only.

## Loop data comment

The loop id, the start percent and time, the coordinator's folder, the transcript file of each
coordinator session, the repo profile, the kickoff
word for word and each later owner change to it, and for each ticket: its branches, its running agents, its
review rounds (heads, counts, open findings), its decisions and its cleanup. For each ticket, the
loop data also holds each "yes <ticket>" answer of the owner with its Needs you line, word for
word. End with the retro lines: the time of each retro, and each cost seen in the run, with its
count.

Write a log edit to a file first, then post it in a later call, so that a failed write cannot post
an old body.
