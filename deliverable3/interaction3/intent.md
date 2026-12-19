# Interaction 3: intent

## 1. Goal

Let a client test each action on its own: the Final Answer, the guessing response and now the guess.

## 2. Priorities

1. The order of the responses first, because both guess flows depend on it: the player after the guesser responds first.
2. Then the guess flow, where the client makes the guess.
3. Then the guessing response flow, where a player now owns the guess.
4. The connected match, with guesses and Final Answers together, waits for interaction 4.

## 3. Modules

| Module | Change | Responsibility |
|---|---|---|
| `isolated-config` | Renamed from `config`. Modified: it has a guess flow, and the guess of the guessing response flow now has a guesser | Builds and runs scenarios for one flow at a time: Final Answer, guessing response or guess. |
| `turn-flow` | Modified: a guessing response round starts from a player's guess, begins after the guesser and leaves them out | Turn order, elimination and the end of a match or a guessing response round. |
| `guess` | Modified: only examples, where player 1 now guesses and players 2 and 3 respond | Checks the guess a player makes, requires the other players to respond to it, and tells each player only what they may know about its outcome. |
| `action` | Modified: only the text and two test cases about the order of a sub turn | What every action has in common: who must act, who submits the move, whether there is a choice, and which action is required next. |
| `randomness` | Modified: only the new name of `isolated-config` | Picks distinct items at random from the global set. |
| `final-answer` | Unchanged | Judges a player's single final answer and gives the outcome. |
| `guessing-response` | Unchanged | Decides the allowed responses to a guess and rejects any other. |
| `item-collection` | Unchanged | Defines the global set, its subsets and the remaining set, and keeps them from overlapping. |

Test cases that went away:

| Before | Why |
|---|---|
| `config` G5 and GI6, about a very large guess | The size of a guess is no longer a setting |
| `turn-flow` G7, nobody is eliminated in a round | A round no longer holds player statuses, so it cannot eliminate anyone |

## 4. Decisions

New rules:

- **D45. One guess, two sides.** The guessing response flow and the guess flow play the same guess, with the same steps. Position 1 always guesses. In the first flow the client responds as position 2, so it is always asked first. In the second the client guesses.
- **D46. One guess per scenario.** The scenario finishes after the response: when an item is shown, or when everyone has skipped.
- **D47. The round collects, `guess` decides.** The round of `turn-flow` only keeps who responded what. `guess` says who must respond and gives the outcome, so the shown item is never kept twice.
- **D48. A tester sees more than a player.** The report has the full outcome and what each player sees of it. `clientGuessFor` also receives every set, so a test can aim its guess. In a real game a player gets neither.
- **D49. Module name.** `config` is now `isolated-config`, because each scenario tests one flow on its own. The connected flows will be in `connected-config`.

Changed rules:

- **D7. Ownership.** `final-answer` and `guess` decide outcomes, `turn-flow` runs the turns, and `isolated-config` holds no game rules. The client is position 1, or position 2 in the guessing response flow. The others are opponents acting at random.
- **D15. Guess.** It has the same number of items as the Final Answer Set, distinct and from the global set. It may hold items of any set, including the guesser's own, so a player can bluff. This now holds for every guess, also the automatic ones used for testing.
- **D17. Response order.** The player after the guesser responds first, then the next ones, going around once. With 3 players, if player 2 guesses, the order is 3, 1. Before, it was always from position 1 to N.
- **D18. End of a guessing round.** The first shown item ends it; otherwise it ends after the last player who must respond. It has no winner, loser or elimination.
- **D19. Isolation.** A guessing round and a final-answer match do not affect each other. A round now starts from a player's guess, but not yet from a turn of a match.
- **D20. One flow per scenario.** The client chooses `FinalAnswer`, `GuessingResponse` or `Guess`. The first deals only the Final Answer Set. The other two deal it and every Player Set.
- **D21. Player Sets.** Every player gets the same number of random items, from what the Final Answer Set leaves. All the sets must fit in the global set; what is left is the Remaining Item Set.
- **D22. Automatic guess.** In the guessing response flow, position 1 guesses random items of the whole global set. Before, nobody owned the guess and its size was a setting.
- **D23. Moves.** The client's answer, response or guess comes from a function it provides. Opponents act at random among allowed moves.
- **D24. Names say their flow.** A function that belongs to one flow carries that flow's name. What several flows use has a neutral name.
- **D27. Sub turn.** A chained action is required from every player except the one whose action requires it, eliminated players included. The main turn waits.

Rules carried over, unchanged:

- **D1. Exact answer.** One attempt. A correct answer has the same size as the Final Answer Set and every correct item. Order is ignored.
- **D2. Invalid answers are errors.** An empty, duplicated or wrong-size answer, or one with an item not in the global set, raises `InvalidFinalAnswer`, changes no state and eliminates no one.
- **D3. Collections.** Items are plain numbers. The global set has at least 3 items (see D43); before, 2 were enough. The Final Answer Set is never empty and is smaller than the global set.
- **D4. Injected randomness.** The random source is a parameter, so runs can be reproduced.
- **D5. Turns.** At least 2 players, position 1 to N, no wrap-around. Each player answers at most once.
- **D6. Exactly one winner.** A correct answer wins and ends the match. A wrong answer eliminates. The last `Active` player wins at once, without answering.
- **D8. Test kinds.** Results, invalid input and precondition failures are listed separately.
- **D9. Subsets.** Every subset has at least one item, is smaller than the global set, and shares no item with another subset.
- **D10. Remaining set.** It is what a partition leaves over, so all sets together match the global set. It is the one set that may be empty. A partition has at least one subset.
- **D11. Kinds of subset.** The Final Answer Set exists at most once and is what `final-answer` judges against. Each player has at most one Player Set, identified by position. New kinds follow D9 and D10.
- **D12. No drawing.** `item-collection` receives items; choosing them at random stays in `randomness`.
- **D13. One source of sets.** `final-answer` and `turn-flow` receive the partition instead of a loose Final Answer Set. The match does not own it.
- **D14. Response to a guess.** With no matching item the responder must skip. With one, they must show it. With several, they show exactly one of their choice. So a skip proves the responder holds none of the guessed items.
- **D16. Choice is an input.** The responder's choice is given to `guessing-response`, which only checks it.
- **D25. Action and move.** The action is the step a player takes, and the move is what they submit for it. Every action takes exactly one allowed move. Allowed does not mean correct: an incorrect Final Answer is allowed and loses.
- **D26. Main and chained.** A player picks one main action on their turn: a guess or a Final Answer. A chained action only happens because another action requires it. A kind of action is always one or the other.
- **D28. Active and passive.** Several allowed moves make an `ActiveAction`, exactly one a `PassiveAction`. This is counted each time, never stored in the kind. No rule treats the two differently, but both names are defined so that whoever implements the game, a human or an AI agent, considers the idea.
- **D29. Own moves.** A player still in the match always submits their own move, even in a `PassiveAction`. It keeps the game interactive, and it does not reveal that they had only one option.
- **D30. Eliminated players.** They can stay and watch, but do no main action. They still respond to guesses, because they hold items the others need to rule out. The engine submits the response, picked at random among the allowed ones.
- **D31. No hints from the engine.** The engine never tells the others whether an action was active or passive. It takes the same step with one allowed move or several, so its speed reveals nothing.
- **D32. Each module checks its own moves.** `action` never looks inside a move, so a new kind of action needs no change there.
- **D33. Not an action.** The automatic win of the last remaining player is not an action, because nobody submits a move.
- **D34. Vocabulary at the end.** The new terms are defined in `action` and `guess` for now. They are reviewed and added to `vocabulary.md` at the end of the delivery.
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

What interaction 4 starts from:

- **No winner.** Main turns stop after position N, so a match where everyone guesses would end with no winner, against D6.
- **Choosing an action.** In a match, a player must be able to pick a guess or a Final Answer on their turn. Today every turn of a match is a Final Answer.
- **Eliminated players.** A round already asks them, but in a match the engine must submit their response (D30).

Deliberately left out: guesses and Final Answers in the same match, what a player remembers from earlier guesses, longer chains of actions, unequal Player Sets, opponent strategy, scoring, player names and data, item identity, and presentation. Game flow and time limits, including cyclic main turns and players who leave or are slow, belong to another delivery.
