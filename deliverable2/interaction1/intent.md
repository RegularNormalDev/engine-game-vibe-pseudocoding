# Interaction 1: intent

## 1. Goal

Start delivery 2 from the output of delivery 1. This interaction is the baseline: it summarizes what delivery 1 established, and changes no rule. The step-by-step history of delivery 1 is in the `delivery1` branch.

## 2. Priorities

In delivery 1, in this order:

1. Judging the final answer, the most critical rule of the engine, so correctness and test coverage came before breadth.
2. Drawing the correct collection at random, reproducibly.
3. Turn-based play, with win and lose rules.
4. Running average and edge case scenarios at different scales.
5. Making every match end with exactly one winner.

## 3. Modules

All four come from delivery 1.

| Module | Responsibility |
|---|---|
| `final-answer` | Judges a player's single final answer (`Correct` or `Incorrect`), and gives the `Won` or `Lost` outcome and the automatic win of the last remaining player. |
| `randomness` | Picks distinct items at random from the global set. |
| `turn-flow` | Turn order, elimination and the end of the match. |
| `config` | Builds and runs scenarios from global set size, subset size and player count. |

## 4. Decisions

Rules in force:

- **D1. Exact answer.** One attempt. A correct answer has the same size as the correct collection and every correct item. Order is ignored.
- **D2. Invalid answers are errors.** An empty, duplicated or wrong-size answer raises `InvalidFinalAnswer`, changes no state and eliminates no one.
- **D3. Collections.** Items are plain numbers. The global set has at least 2 items. The correct collection is never empty and is smaller than the global set.
- **D4. Injected randomness.** The random source is a parameter, so runs can be reproduced.
- **D5. Turns.** At least 2 players, position 1 to N, no wrap-around. Each player answers at most once.
- **D6. Exactly one winner.** A correct answer wins and ends the match. A wrong answer eliminates. The last `Active` player wins at once, without answering.
- **D7. Ownership.** `final-answer` decides outcomes, `turn-flow` applies them, `config` holds no game rules. Position 1 is the client, the others are opponents answering at random.
- **D8. Test kinds.** Game results, invalid input and precondition failures are listed separately.

Deliberately left out: cyclic turns, scoring, time limits, player names and data, item identity, and presentation.
