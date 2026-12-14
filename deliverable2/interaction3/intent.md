# Interaction 3: intent

## 1. Goal

Play `guessing-response` in turns: add a guessing round to `turn-flow` that uses the same turn order as the final answer.

## 2. Priorities

Delivery and test purpose first: a simple flow to play each main module on its own. `turn-flow` and `config` may be refactored or removed later. Only `turn-flow` changes here.

## 3. Modules

| Module | Change | Responsibility |
|---|---|---|
| `turn-flow` | Modified: adds the guessing round; the final-answer match is unchanged | Turn order, elimination and the end of a match or a guessing round. |
| `guessing-response` | Unchanged | Decides the allowed responses to a guess and rejects any other. |
| `item-collection` | Unchanged | Defines the global set, its subsets and the remaining set, and keeps them from overlapping. |
| `final-answer` | Unchanged | Judges a player's single final answer and gives the outcome. |
| `randomness` | Unchanged | Picks distinct items at random from the global set. |
| `config` | Unchanged | Builds and runs final-answer scenarios. |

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
- **D17. Response order.** Players respond to a guess from position 1 to N, with no wrap-around.
- **D18. End of a guessing round.** The first shown item ends it; otherwise it ends after position N. It has no winner, loser or elimination.
- **D19. Isolation.** A guessing round and a final-answer match do not affect each other. The guess is an input; no player makes it yet.

Deliberately left out: dealing Player Sets and generating guesses in `config`, a player's guess action, combining guessing and final answer in one turn, how opponents choose what to show, who sees the shown item, cyclic turns, scoring, time limits, player names and data, item identity, and presentation.
