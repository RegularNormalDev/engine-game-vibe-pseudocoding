# Interaction 5: intent

## 1. Goal

Give confusing names clear ones, now that there are two flows. No rule and no test result changes.

## 2. Priorities

Names that did not say which flow they belong to come first, then other unclear functions, settings and fields.

## 3. Modules

| Module | Change | Responsibility |
|---|---|---|
| `turn-flow` | Modified: renames, and a shared `startTurnOrder` helper | Turn order, elimination and the end of a match or a guessing response round. |
| `config` | Modified: renames | Builds and runs scenarios for one flow at a time. |
| `final-answer` | Modified: renames | Judges a player's single final answer and gives the outcome. |
| `guessing-response` | Modified: renames | Decides the allowed responses to a guess and rejects any other. |
| `item-collection` | Modified: renames | Defines the global set, its subsets and the remaining set, and keeps them from overlapping. |
| `randomness` | Unchanged | Picks distinct items at random from the global set. |

Renames:

| Before | Now |
|---|---|
| `startMatch`, `playTurn`, `isOver` | `startFinalAnswerMatch`, `playFinalAnswerTurn`, `isFinalAnswerMatchOver` |
| `GuessingRound`, `startGuessingRound`, `playGuessTurn`, `isGuessingRoundOver` | `GuessingResponseRound`, `startGuessingResponseRound`, `playGuessingResponseTurn`, `isGuessingResponseRoundOver` |
| `resolveFinalAnswer`, `resolveLastRemaining` | `outcomeOfFinalAnswer`, `outcomeForRemainingPlayers` |
| `Match`, `advance` | `TurnOrder`, `advanceTurn` |
| `respondToGuess`, `opponentResponse` | `acceptResponse`, `randomOpponentResponse` |
| `runFinalAnswer`, `runGuessingResponse` | `runFinalAnswerScenario`, `runGuessingResponseScenario` |
| `GuessingConfig`, `validateGuessingConfig`, `runGuessingScale` | `GuessingResponseConfig`, `validateGuessingResponseConfig`, `runGuessingResponseScale` |
| `validateCommon`, `validateTogether` | `validateCommonSettings`, `validateSubsetsTogether` |
| `subsetSize`, `globalSet` | `finalAnswerSetSize`, `globalItemSet` |
| `remaining`, `remainingItems` | `remainingItemSet`, `computeRemainingItemSet` |
| `remainingCount` | `remainingPlayerCount` |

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
- **D20. One flow per scenario.** The client chooses `FinalAnswer` or `GuessingResponse`. The first has no Player Set, the second no Final Answer Set.
- **D21. Player Sets.** Every player gets the same number of random items. All of them must fit in the global set; what is left stays in the Remaining Set.
- **D22. Generated guess.** `config` draws a chosen number of random items from the whole global set.
- **D23. Moves.** The client's answer or response comes from a function it provides. Opponents act at random among valid moves.
- **D24. Names say their flow.** A function that belongs to one flow carries that flow's name. What both flows use has a neutral name.

Deliberately left out: combining both flows in one game, a player's guess action, unequal Player Sets, opponent strategy, who sees the shown item, cyclic turns, scoring, time limits, player names and data, item identity, and presentation.
