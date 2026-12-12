# Interaction 5: intent

## 1. Goal

Fix a bug found in interaction 4: `resolveLastRemaining(0)` returned `Undecided` ("nobody wins"), but zero remaining players can never happen. Remove every "no winner" outcome, and make sure a match never has more than one winner, so that each match ends with exactly one `Winner`.

## 2. Priorities

1. The rules match the real state transitions: a single active player becomes `Winner` before any further turn.
2. Remove the dead outcomes first, then keep the tests consistent with the rules.
3. Test cases written before the pseudocode (TDD).

## 3. Modules

| Module | Change | Summary |
|---|---|---|
| `final-answer` | Modified | W5 (zero remaining is `Undecided`) removed. `resolveLastRemaining` asserts `remainingCount >= 1`. Former W6 is now W5 and W6 is the zero-remaining precondition. |
| `randomness` | Unchanged | Copied from interaction 4. |
| `turn-flow` | Modified | F7 rewritten: position N is never asked to answer. `isOver` is true when a `Winner` exists. `playTurn` ends the match on a correct answer and runs the last-remaining rule only after an elimination. F3 tightened; F13 and F14 added. |
| `config` | Modified | E8 ends with exactly one `Winner`. S1 and E11 check that only one `Winner` exists. `winnerPosition` is always present. |

## 4. Decisions

- **D1. Every match ends with exactly one `Winner`.** A wrong answer eliminates; the last `Active` player wins at once, before its turn. There is no outcome with nobody winning.
- **D2. Zero remaining players is impossible.** It is a precondition assert in `resolveLastRemaining`, not a result.
- **D3. At most one `Winner`.** A correct answer ends the match at once. The last-remaining rule runs only after an elimination, never after a correct answer. Without this, a correct answer with one other `Active` player left made both players `Winner`.
- **D4. `isOver` is the `Winner` check only.** The "no `Active` player" branch is removed because it can no longer be reached.
- **D5. Unchanged rules.** Invalid answers are errors (interaction 4, D3). Linear order and `turn-flow` F6 are unchanged.
- **D6. Snapshots kept.** Interactions 1 to 4 are not edited. Their `intent.md` files still show the earlier wording.
