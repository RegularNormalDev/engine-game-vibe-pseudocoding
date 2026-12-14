# Interaction 1: intent

## 1. Goal

Start delivery 2 from the output of delivery 1, and add the sets of items the next steps need: a new module, `item-collection`, connected to the other modules. One rule of delivery 1 changes (D2). The step-by-step history of delivery 1 is in the `delivery1` branch.

## 2. Priorities

The item sets come first, because the `guessing-response` module depends on a player holding their own items. The sets are defined so that new kinds of subset can be added later. They were defined first, then connected to the existing modules.

In delivery 1, in this order:

1. Judging the final answer, the most critical rule of the engine, so correctness and test coverage came before breadth.
2. Drawing the Final Answer Set at random, reproducibly.
3. Turn-based play, with win and lose rules.
4. Running average and edge case scenarios at different scales.
5. Making every match end with exactly one winner.

## 3. Modules

| Module | Change | Responsibility |
|---|---|---|
| `item-collection` | New | Defines the global set, its subsets and the remaining set, and keeps them from overlapping. |
| `final-answer` | Modified: takes a partition, reads the Final Answer Set from it, rejects unknown items | Judges a player's single final answer (`Correct` or `Incorrect`), and gives the `Won` or `Lost` outcome and the automatic win of the last remaining player. |
| `randomness` | Modified: uses the global set definition of `item-collection` | Picks distinct items at random from the global set. |
| `turn-flow` | Modified: `playTurn` takes a partition | Turn order, elimination and the end of the match. |
| `config` | Modified: builds the Final Answer Set and the partition | Builds and runs scenarios from global set size, subset size and player count. |

## 4. Decisions

Rules in force:

- **D1. Exact answer.** One attempt. A correct answer has the same size as the Final Answer Set and every correct item. Order is ignored.
- **D2. Invalid answers are errors.** An empty, duplicated or wrong-size answer, or one with an item not in the global set, raises `InvalidFinalAnswer`, changes no state and eliminates no one.
- **D3. Collections.** Items are plain numbers. The global set has at least 2 items. The Final Answer Set is never empty and is smaller than the global set.
- **D4. Injected randomness.** The random source is a parameter, so runs can be reproduced.
- **D5. Turns.** At least 2 players, position 1 to N, no wrap-around. Each player answers at most once.
- **D6. Exactly one winner.** A correct answer wins and ends the match. A wrong answer eliminates. The last `Active` player wins at once, without answering.
- **D7. Ownership.** `final-answer` decides outcomes, `turn-flow` applies them, `config` holds no game rules. Position 1 is the client, the others are opponents answering at random.
- **D8. Test kinds.** Game results, invalid input and precondition failures are listed separately.
- **D9. Subsets.** Every subset has at least one item, is smaller than the global set, and shares no item with another subset.
- **D10. Remaining set.** It is what a partition leaves over, so all sets together match the global set. It is the one set that may be empty. A partition has at least one subset.
- **D11. Kinds of subset.** The Final Answer Set exists at most once and is what `final-answer` judges against. Each player has at most one Player Set, identified by position. New kinds follow D9 and D10.
- **D12. No drawing.** `item-collection` receives items; choosing them at random stays in `randomness`.
- **D13. One source of sets.** `final-answer` and `turn-flow` receive the partition instead of a loose Final Answer Set. The match does not own it.

Deliberately left out: the `guessing-response` module, dealing Player Sets, cyclic turns, scoring, time limits, player names and data, item identity, and presentation.
