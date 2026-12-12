# Interaction 5: intent

## 1. Goal

Fix a bug found in interaction 4: `resolveLastRemaining(0)` returned `Undecided` ("nobody wins"), but zero remaining players can never happen. Remove every "no winner" outcome so that each match ends with exactly one `Winner`.

## 2. Priorities

1. The rules match the real state transitions: a single active player becomes `Winner` before any further turn.
2. Remove the dead outcomes first, then keep the tests consistent with the rules.
3. Test cases written before the pseudocode (TDD).

## 3. Modules

| Module | Change | Summary |
|---|---|---|
| `final-answer` | Modified | W5 (zero remaining is `Undecided`) removed. `resolveLastRemaining` asserts `remainingCount >= 1`. Former W6 is now W5 and W6 is the zero-remaining precondition. |
| `randomness` | Unchanged | Copied from interaction 4. |
| `turn-flow` | Modified | F7 rewritten: position N is never asked to answer. `isOver` is true when a `Winner` exists. Notes state that a match always ends with exactly one `Winner`. |
| `config` | Modified | E8 ends with exactly one `Winner`. `winnerPosition` is always present. |

## 4. Decisions

- **D1. Every match ends with exactly one `Winner`.** A wrong answer eliminates; the last `Active` player wins at once, before its turn. There is no outcome with nobody winning.
- **D2. Zero remaining players is impossible.** It is a precondition assert in `resolveLastRemaining`, not a result.
- **D3. `isOver` is the `Winner` check only.** The "no `Active` player" branch is removed because it can no longer be reached.
- **D4. Unchanged rules.** Invalid answers are errors (interaction 4, D3). Linear order and `turn-flow` F6 are unchanged.
- **D5. Snapshots kept.** Interactions 1 to 4 are not edited. Their `intent.md` files still show the earlier wording.
