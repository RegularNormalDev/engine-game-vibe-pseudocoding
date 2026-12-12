# Interaction 5: intent

## 1. Goal

Fix a bug found in interaction 4: `resolveLastRemaining(0)` returned `Undecided` ("nobody wins"), but zero remaining players can never happen. Remove every "no winner" outcome, and make sure a match never has more than one winner, so that each match ends with exactly one `Winner`. Then clean up the test cases: remove duplicates, and separate game results from invalid input and precondition failures.

## 2. Priorities

1. The rules match the real state transitions: a single active player becomes `Winner` before any further turn.
2. Remove the dead outcomes first, then keep the tests consistent with the rules.
3. Each test case checks one thing, and its kind (result, invalid input, precondition failure) is clear from its table and its ID.
4. Test cases written before the pseudocode (TDD).

## 3. Modules

Test IDs below are the final ones in this interaction.

| Module | Change | Summary |
|---|---|---|
| `final-answer` | Modified | The zero-remaining `Undecided` case is removed; `resolveLastRemaining` asserts `remainingCount >= 1` (P3). Tests split into results (T1–T5, W1–W4), invalid input (I1–I7) and precondition failures (P1–P3). P2 is new: a duplicate in the correct collection fails its assert. |
| `randomness` | Modified | Tests only. Old T10 removed (it repeated T1 and T3). Split into results (T1–T4), invalid input (I1–I3) and precondition failures (P1–P3). P3 is new: a duplicate in the global set fails its assert. |
| `turn-flow` | Modified | `isOver` is true when a `Winner` exists. `playTurn` ends the match on a correct answer and runs the last-remaining rule only after an elimination. Old F7, F9 and F10 merged into F6 (position 3 wins without answering, with random opponent answers). F8 and F9 check exactly one `Winner` after a correct answer. Tests split into results (F1–F9), invalid input (I1) and precondition failures (P1–P2). |
| `config` | Modified | T3 ends with exactly one `Winner`. T1 and T4 check that only one `Winner` exists. `winnerPosition` is always present. Tests split into results (T1–T4), invalid input (I1–I10) and scale runs (R1–R2); no precondition can fail through `config`. |

## 4. Decisions

- **D1. Every match ends with exactly one `Winner`.** A wrong answer eliminates; the last `Active` player wins at once, before its turn. There is no outcome with nobody winning.
- **D2. Zero remaining players is impossible.** It is a precondition assert in `resolveLastRemaining`, not a result.
- **D3. At most one `Winner`.** A correct answer ends the match at once. The last-remaining rule runs only after an elimination, never after a correct answer. Without this, a correct answer with one other `Active` player left made both players `Winner`.
- **D4. `isOver` is the `Winner` check only.** The "no `Active` player" branch is removed because it can no longer be reached.
- **D5. Three kinds of test case.** Results (`T`, `W`, `F`) are game outcomes. Invalid input (`I`) is an expected error or `Invalid` return for an unexpected input. Precondition failures (`P`) are failed asserts: the caller broke the contract. Each kind has its own table, and an implementation tests them differently.
- **D6. No duplicate tests.** A case that only repeats another is removed or merged.
- **D7. Unchanged rules.** Invalid answers are errors (interaction 4, D3). Linear order is unchanged, and so is the content of the last-player case (old F6, now F5).
- **D8. Snapshots kept.** Interactions 1 to 4 are not edited. Their `intent.md` files still show the earlier wording.
