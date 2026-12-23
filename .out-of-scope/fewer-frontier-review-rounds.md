# Only one review round in frontier

`frontier` runs a later review round after each fix of a Critical or Important finding, up to
round 3. It is the only review loop of a ticket. `settle` uses the same loop for a PR that is already
open.

## Why one round is out of scope

Fixes add defects, and a second Reviewer finds defects that the first one missed. An audit in
December 2026 judged the Critical and Important findings of 39 code changes in three repos. It
counted 146 real defects:

| Round | Real defects | Share |
|---|---|---|
| 1 | 99 | 68 % |
| 2 | 30 | 21 % |
| 3 | 11 | 8 % |
| 4 and later | 6 | 4 % |

About half of the round-2 defects were in the original code. From round 3, 12 of 17 defects came
from an earlier fix or merge. These counts keep rounds 2 and 3, and they do not support a second
loop after them. The judgement is one reader's, and it did not look for defects that reached users.

To reopen this, bring per-round counts that show that later rounds find nothing real.

## Prior requests

- #193: "run one frontier review round when settle reviews next"
