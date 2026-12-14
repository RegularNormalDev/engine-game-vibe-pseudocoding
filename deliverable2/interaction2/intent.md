# Interaction 2: intent

## 1. Goal

Build the core of `guessing-response`: given a guess, decide how a player may respond from their Player Set.

## 2. Priorities

The response rule comes first, on its own. Connecting it to `turn-flow` and `config` is left to the next interaction.

## 3. Modules

| Module | Change | Responsibility |
|---|---|---|
| `guessing-response` | New | Decides the allowed responses to a guess and rejects any other. |
| `item-collection` | Unchanged | Defines the global set, its subsets and the remaining set, and keeps them from overlapping. |
| `final-answer` | Unchanged | Judges a player's single final answer and gives the outcome. |
| `randomness` | Unchanged | Picks distinct items at random from the global set. |
| `turn-flow` | Unchanged | Turn order, elimination and the end of the match. |
| `config` | Unchanged | Builds and runs scenarios from global set size, subset size and player count. |

## 4. Decisions

Rules in force:

- **D1. Exact answer.** One attempt. A correct answer has the same size as the Final Answer Set and every correct item. Order is ignored.
- **D2. Invalid answers are errors.** An empty, duplicated or wrong-size answer, or one with an item not in the global set, raises `InvalidFinalAnswer`, changes no state and eliminates no one.
- **D3. Collections.** Items are plain numbers. The global set has at least 2 items. The Final Answer Set is never empty and is smaller than the global set.
- **D4. Injected randomness.** The random source is a parameter, so runs can be reproduced.
- **D5. Turns.** At least 2 players, position 1 to N, no wrap-around. Each player answers at most once.
- **D6. Exactly one winner.** A correct answer wins and ends the match. A wrong answer eliminates. The last `Active` player wins at once, without answering.
- **D7. Ownership.** `final-answer` decides outcomes, `turn-flow` applies them, `config` holds no game rules. Position 1 is the client, the others are opponents answering at random.
- **D8. Test kinds.** Results, invalid input and precondition failures are listed separately.
- **D9. Subsets.** Every subset has at least one item, is smaller than the global set, and shares no item with another subset.
- **D10. Remaining set.** It is what a partition leaves over, so all sets together match the global set. It is the one set that may be empty. A partition has at least one subset.
- **D11. Kinds of subset.** The Final Answer Set exists at most once and is what `final-answer` judges against. Each player has at most one Player Set, identified by position. New kinds follow D9 and D10.
- **D12. No drawing.** `item-collection` receives items; choosing them at random stays in `randomness`.
- **D13. One source of sets.** `final-answer` and `turn-flow` receive the partition instead of a loose Final Answer Set. The match does not own it.
- **D14. Response to a guess.** With no matching item the responder must skip. With one, they must show it. With several, they show exactly one of their choice. So a skip proves the responder holds none of the guessed items.
- **D15. Guess.** Any number of items from 1 to global size - 1, distinct and from the global set. It may hold items of any set.
- **D16. Choice is an input.** The responder's choice is given to `guessing-response`, which only checks it.

Deliberately left out: connecting `guessing-response` to `turn-flow` and `config`, dealing Player Sets, who responds and in what order, how opponents choose what to show, who sees the shown item, cyclic turns, scoring, time limits, player names and data, item identity, and presentation.
