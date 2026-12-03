# Effort picking

High is the default. Spend effort where a mistake is expensive.

| Level | Reach for it when |
|---|---|
| `low` | One file, established pattern, deterministic check verifies the result |
| `medium` | Clear project change whose test suite defines done |
| `high` | Multi-file work or debugging with an unclear cause |
| `xhigh` | Security-sensitive work or changes across module boundaries |
| `max` | Subtle concurrency, memory safety, or protocol correctness |

`ultracode` is a keyword that I type, not an effort level. It fits exhaustive audits where
parallel review materially improves coverage.
