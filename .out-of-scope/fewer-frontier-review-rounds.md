# Fewer frontier review rounds before settle

`frontier` keeps up to three review rounds before it opens the PR, also when
`settle` reviews the PR next.

## Why this is out of scope

The Review step stops after a round with no new finding. So rounds 2 and 3 run
only to check the fixes of round 1. Without them, those fixes reach `settle`
unchecked, and each new defect there costs an address pass of a limited budget.

A change for speed needs a measurement first. To reopen this, bring per-round
counts that show that rounds 2 and 3 found nothing that `settle` would have
counted.

## Prior requests

- #193: "run one frontier review round when settle reviews next"
