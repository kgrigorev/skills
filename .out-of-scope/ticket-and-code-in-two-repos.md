# A frontier rule for a ticket whose code ships in another repo

`frontier` does not say where the close of a ticket goes when the ticket is a file in one repo and
its code ships in another one. Its Ship and Close steps are written for one repo.

## Why this is out of scope

One run met the case, and it found the correct pattern in an earlier ticket of the same set. When
this was decided, only one open ticket in the owner's four active repos was of this kind. The rule
would add text that each `frontier` run reads, for a rare case.

The pattern needs no new rule. The claim PR in the ticket's repo stays separate and carries the
close, and its body ends with `Merge after <code PR URL>`, as `skills/pull-request/SKILL.md`
"Open a PR" says for a PR that depends on a PR in another repo.

To reopen this, bring a new ticket set whose tickets ship their code in another repo.

## Prior requests

- #210: "close a ticket whose code ships in another repo"
