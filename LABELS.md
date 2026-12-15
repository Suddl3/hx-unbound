# Labels

The same small set in each repository that takes issues. Every issue gets one area label and one `hw:` label; the others are added when they apply.

## Area

| Label | Meaning |
|---|---|
| `firmware` | Code or tools in hx-unbound-floor: build stages, M4 and SHARC modules, the browser builder. |
| `editor` | Code in hx-edit-unbound. |
| `documentation` | Documentation only: READMEs, guides, notes. No change to what the code does. |

## Hardware needed

| Label | Meaning |
|---|---|
| `hw: none` | Can be done and checked fully on a computer (tests, emulator, simulator, reading). |
| `hw: floor` | Needs a Helix Floor to finish or to check the result. |
| `hw: lt` | Needs a Helix LT. |
| `hw: rack` | Needs a Helix Rack. |

## Kind of work

| Label | Meaning |
|---|---|
| `help wanted` | Open to anyone. The maintainers are not working on it. |
| `good first issue` | Small and self-contained; the issue says where to start. |
| `test request` | No code: run something on a unit and report what happened. |
| `port` | Bringing HX Unbound work to another unit. Owned by people who have that unit. |
| `needs owner` | Nobody is on it, and it needs someone with the right unit or skills to take it on. |

## Hub only

| Label | Meaning |
|---|---|
| `wish` | A feature someone would like, filed with the hub's wish form. It is on the [wish list](WISHLIST.md) only if a maintainer has added it there. |

Twelve shared labels, plus `wish` in the hub. `help wanted`, `good first issue` and `documentation` are GitHub's own default labels, kept under their usual names (GitHub points newcomers at `good first issue`) with the meanings above. The other nine were added. GitHub's remaining defaults (`bug`, `enhancement`, `question` and others) are still there and can be used as usual.
