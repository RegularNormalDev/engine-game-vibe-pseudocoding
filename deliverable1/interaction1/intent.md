# Interaction 1: intent

## 1. Goal

Build the most basic behavior of the `final-answer` module: judge whether a player's single final answer exactly matches the correct collection of items. This is the most critical rule of the game engine, so correctness and test coverage come before breadth.

## 2. Priorities

1. The exact-match rule for one item (N = 1) and for N items.
2. Test cases written before the pseudocode (TDD).
3. No scoring, turn flow, or input handling yet. Those belong to later modules.

## 3. Modules

| Module | Change | Summary |
|---|---|---|
| `final-answer` | Created | `evaluateFinalAnswer(correctCollection, finalAnswer)` returns `Correct` or `Incorrect`. Test cases T1 to T12 are in `final-answer/final-answer-pseudocode.md`. |

## 4. Decisions

- **D1. Strict size.** The final answer must have exactly as many items as the correct collection. Fewer or more items is `Incorrect`. Reason: extra items would give the player an advantage.
- **D2. No duplicates.** A final answer containing a duplicate is `Incorrect`. Reason: duplicates must not be allowed to fill the place of a missing item.
- **D3. No empty collections.** The correct collection has one or N items and is never empty. An empty final answer against a non-empty collection is `Incorrect`.
- **D4. Plain numeric items.** Items are numbers compared by equality. Item identity is deferred to a later interaction.
- **D5. Single attempt.** The final answer is given once. There is no retry, so the function is called once per round and its result is final.
- **D6. Pure evaluation.** The function only evaluates and does not change state. Reason: keeps the most critical rule easy to test and to port to any language.
- **D7. Deliberately left out:** scoring, time limits, hints, and how items are shown to the player.
