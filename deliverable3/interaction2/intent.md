# Interaction 2: intent

## 1. Goal

Build the guess: the main action in which a player asks the others about items and gets a private outcome.

## 2. Priorities

1. The guess checks its own move first, so that a bad guess never reaches the other players.
2. Then who must respond, and what the guess gets back.
3. Then who may know what. This idea is new: until now, no rule said who sees a shown item.
4. Playing guesses in turns waits for interaction 3.

## 3. Modules

| Module | Change | Responsibility |
|---|---|---|
| `guess` | Created | Checks the guess a player makes, requires the other players to respond to it, and tells each player only what they may know about its outcome. |
| `guessing-response` | Modified: it no longer checks the guess | Decides the allowed responses to a guess and rejects any other. |
| `turn-flow` | Modified: only test cases and notes that no longer matched the guess rules | Turn order, elimination and the end of a match or a guessing response round. |
| `item-collection` | Modified: the global set has at least 3 items, not 2 | Defines the global set, its subsets and the remaining set, and keeps them from overlapping. |
| `config` | Modified: it refuses a global set with fewer than 3 items | Builds and runs scenarios for one flow at a time. |
| `randomness` | Modified: it has its own minimum, 2 items to pick from | Picks distinct items at random from the global set. |
| `final-answer` | Modified: only its smallest game, now with 3 items | Judges a player's single final answer and gives the outcome. |
| `action` | Unchanged | What every action has in common: who must act, who submits the move, whether there is a choice, and which action is required next. |

Test cases that moved or went away:

| Before | Now |
|---|---|
| `guessing-response` I1 to I4, a bad guess | I1 to I4 of `guess` |
| `guessing-response` T8 and T9, the smallest and the largest guess | Removed: the player no longer chooses the size |
| `turn-flow` I4, a guess with an unknown item found at the first response | I3 and I8 of `guess`: refused before anyone responds |

The other test cases of `guessing-response` and `turn-flow` keep their numbers. Their guesses now have 2 items, the size of their Final Answer Set.

The minimum of 3 items changed `item-collection` P1, `randomness` P1 to P3, `config` I1, I2 and GI1, and `final-answer` A3 and A4. It added `item-collection` T12, `randomness` T5 and `config` G8.

## 4. Decisions

New rules:

- **D35. Guess and Final Answer.** Both are main actions with the same number of items and the same item checks. But a guess only asks about items, so nobody wins, loses or is eliminated, even when the guessed items happen to be the same as the items of the Final Answer Set. To win with them, the player must give them as their Final Answer on a later turn. A player can guess again on a later turn.
- **D36. One shown item per guess.** A guess gets back one shown item, or nothing when everyone skips.
- **D37. Everyone skips.** It happens when no other player holds a guessed item: the items are in the Final Answer Set, the guesser's own Player Set, the Remaining Item Set, or a mix of them. The engine never says which, and the other players cannot tell from that guess alone. The guesser can deduce that these are the items of the Final Answer Set only if they hold none of them and the Remaining Item Set is empty.
- **D38. Who knows what.** Everyone, including eliminated players who watch, knows who guessed, which items, who skipped and who showed an item. Only the guesser and the player who showed it know which item it was. Only the player who showed it knows whether they could have shown another, because one guess must not give information about a second item.
- **D39. `Hidden`.** Everyone else sees `Hidden` instead of the shown item. With only 1 item to guess they can deduce it, and the engine still hides it.
- **D40. Checked before anyone responds.** `guess` checks its own move first, as `final-answer` and `guessing-response` do. `guessing-response` trusts the guess it receives.
- **D41. One-way dependency.** As an action, a guessing response needs a guess action first. In the modules, `guess` uses `guessing-response`, and `guessing-response` does not use `guess`.
- **D42. Nobody is left out.** An outcome needs a response from every other player, eliminated or not, up to the first shown item.
- **D43. Smallest game.** The global set has at least 3 items: one for the Final Answer Set, and one for the Player Set of each of 2 players. With only 2, at least one player would hold nothing. `item-collection` checks it for every flow, even when no Player Set is dealt.
- **D44. Picking needs 2 items.** While the Player Sets are dealt, as few as 2 items can be left to pick from. So `randomness` has its own minimum, one item to pick and one to leave, instead of the one of the global set.

Changed rules:

- **D3. Collections.** Items are plain numbers. The global set has at least 3 items (see D43); before, 2 were enough. The Final Answer Set is never empty and is smaller than the global set.
- **D15. Guess.** It has the same number of items as the Final Answer Set, distinct and from the global set. It may hold items of any set, including the guesser's own, so a player can bluff. Before, it could hold from 1 item to global size - 1. `config` still generates guesses of any size for testing (D22), until interaction 3.
- **D19. Isolation.** A guessing round and a final-answer match do not affect each other. The guess is an input of the round; no player makes it in turns yet.
- **D27. Sub turn.** A chained action is required from every player except the one whose action requires it, eliminated players included. The main turn waits. Until guesses are played in turns, D17 still asks everyone.
- **D34. Vocabulary at the end.** The new terms are defined in `action` and `guess` for now. They are reviewed and added to `vocabulary.md` at the end of the delivery.

Rules carried over, unchanged:

- **D1. Exact answer.** One attempt. A correct answer has the same size as the Final Answer Set and every correct item. Order is ignored.
- **D2. Invalid answers are errors.** An empty, duplicated or wrong-size answer, or one with an item not in the global set, raises `InvalidFinalAnswer`, changes no state and eliminates no one.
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
- **D16. Choice is an input.** The responder's choice is given to `guessing-response`, which only checks it.
- **D17. Response order.** Players respond to a guess from position 1 to N, with no wrap-around.
- **D18. End of a guessing round.** The first shown item ends it; otherwise it ends after position N. It has no winner, loser or elimination.
- **D20. One flow per scenario.** The client chooses `FinalAnswer` or `GuessingResponse`. The first has no Player Set, the second no Final Answer Set.
- **D21. Player Sets.** Every player gets the same number of random items. All of them must fit in the global set; what is left stays in the Remaining Set.
- **D22. Generated guess.** `config` draws a chosen number of random items from the whole global set.
- **D23. Moves.** The client's answer or response comes from a function it provides. Opponents act at random among valid moves.
- **D24. Names say their flow.** A function that belongs to one flow carries that flow's name. What both flows use has a neutral name.
- **D25. Action and move.** The action is the step a player takes, and the move is what they submit for it. Every action takes exactly one allowed move. Allowed does not mean correct: an incorrect Final Answer is allowed and loses.
- **D26. Main and chained.** A player picks one main action on their turn: a guess or a Final Answer. A chained action only happens because another action requires it. A kind of action is always one or the other.
- **D28. Active and passive.** Several allowed moves make an `ActiveAction`, exactly one a `PassiveAction`. This is counted each time, never stored in the kind. No rule treats the two differently, but both names are defined so that whoever implements the game, a human or an AI agent, considers the idea.
- **D29. Own moves.** A player still in the match always submits their own move, even in a `PassiveAction`. It keeps the game interactive, and it does not reveal that they had only one option.
- **D30. Eliminated players.** They can stay and watch, but do no main action. They still respond to guesses, because they hold items the others need to rule out. The engine submits the response, picked at random among the allowed ones.
- **D31. No hints from the engine.** The engine never tells the others whether an action was active or passive. It takes the same step with one allowed move or several, so its speed reveals nothing.
- **D32. Each module checks its own moves.** `action` never looks inside a move, so a new kind of action needs no change there.
- **D33. Not an action.** The automatic win of the last remaining player is not an action, because nobody submits a move.

What interaction 3 starts from:

- **No winner.** Turns stop after position N today, so a match where everyone guesses would end with no winner, against D6.
- **Eliminated players.** `advanceTurn` only visits `Active` players, but eliminated players must still respond to a guess. A sub turn cannot reuse the turn order of the match as it is.
- **Both sets at once.** `config` deals either the Final Answer Set or the Player Sets. A guess needs both, and its size comes from the Final Answer Set.
- **Privacy.** The round keeps the shown item openly. Players must only get what `guessOutcomeSeenBy` returns.

Deliberately left out: playing guesses in turns, what a player remembers from earlier guesses, longer chains of actions, unequal Player Sets, opponent strategy, scoring, player names and data, item identity, and presentation. Game flow and time limits, including cyclic turns and players who leave or are slow, belong to another delivery.
