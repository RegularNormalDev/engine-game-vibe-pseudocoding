# Interaction 1: intent

## 1. Goal

Start delivery 4 from the output of delivery 3, and make the rules pure: no rule changes the match it receives. The game plays exactly as before. The step-by-step history of delivery 3 is in the `delivery3` branch.

## 2. Priorities

Delivery 4 works on two things: a real turn mechanism, and the most basic Engine Wrapper, which starts a match from the game settings and holds its state.

1. The files of delivery 3 first, copied as they were, so that every change can be compared with them.
2. Then the pure rules, before any new rule, so that the turn mechanism is written once, in the final style.
3. The turn mechanism and the wrapper come in the next interactions.

## 3. Modules

All of them come from delivery 3. Only `turn` changed. Where a file says that "the next delivery" must review something, it means this one.

| Module | Change | Responsibility |
|---|---|---|
| `turn`: `turn-flow` | Modified: 6 functions return a new match, `matchWithStatus` is new, and so are the test cases U1 to U6 | Whose main turn it is, what a guess or a Final Answer does to the match, and what each player may know of it. |
| `turn`: `sub-turn` | Modified: `playGuessingResponseTurn` returns a new round, and the test case G14 is new | Who responds to a guess, in what order, and when that ends. |
| `action` | Unchanged | What every action has in common: who must act, who submits the move, whether there is a choice, and which action is required next. |
| `guess` | Unchanged | Checks a guess, requires the responses, and decides who knows what about its outcome. |
| `guessing-response` | Unchanged | Decides the allowed responses to a guess and rejects any other. |
| `final-answer` | Unchanged | Judges a player's single final answer and gives the outcome. |
| `item-collection` | Unchanged | Defines the Global Item Set, its subsets and the Remaining Item Set, and keeps them from overlapping. |
| `randomness` | Unchanged | Picks distinct items at random from the Global Item Set. |
| `config`: `item-distribution` | Unchanged | Draws the Final Answer Set and gives each player a Player Set, from the set sizes. |
| `config`: `connected-config` | Unchanged | Only for testing. Plays whole matches between a client and random opponents, and reports them. |
| `config`: `isolated-config` | Unchanged | Only for testing. Builds and runs scenarios for one flow at a time: Final Answer, guessing response or guess. |

## 4. Decisions

New rules:

- **D62. Functional core, imperative shell.** The rules are pure functions over plain records: they receive what they need, return the result, and change nothing they receive. One stateful wrapper around them holds the match. No module is the wrapper yet: the two test configs do its job. The [engine purity map](https://claude.ai/artifact/CHFFe3GpRSnx7yfHDdyga9#layers) shows where the state was at the end of delivery 3.
- **D63. A move gives a new match.** The 7 functions that wrote on the match or the round now return a new one, and the one passed in stays as it was. So a move can be tried without spoiling the match, and an invalid move cannot leave it half changed. Of the 51 rule functions, 41 are pure, and the other 10 only take a random number, which is passed in. In delivery 3, 37 of 50 were pure.
- **D64. Copies.** Changing a copy never changes the original, or the other way around. This prevents accidental changes. Protection against hacking is left out for now.
- **D65. Order.** A list always keeps the order in which it was made, because a random number picks a place in the list, not an item. Otherwise the same random numbers could give a different match. Order still does not matter when items are compared.

D64 and D65 apply to every module, so they are in the pseudocode conventions of `CLAUDE.md`.

Changed rule:

- **D61. Engine rules and testing only.** `turn` and `config` were created to make delivery 3 playable. Each of their files now says which parts are engine rules and which are only for testing. `turn-flow`, `sub-turn` and `item-distribution` hold engine rules in their simplest form, so this delivery reviews the turns and the game settings. `isolated-config` and `connected-config` are only for testing. But `connected-config` also starts the match and asks for each move, and the engine will need its own way to do both. The engine rules have their own test cases outside the two configs, so removing the configs does not lose them.

Rules carried over, unchanged. The wording is the one of delivery 3, so "before" means an earlier step of it:

- **D1. Exact answer.** One attempt. A correct answer has the same size as the Final Answer Set and every correct item. Order is ignored.
- **D2. Invalid answers are errors.** An answer that is empty, has a duplicate, has a different size, or has an item not in the Global Item Set raises `InvalidFinalAnswer`, changes no state and eliminates no one.
- **D3. Collections.** Items are plain numbers. The Global Item Set has at least 3 items (see D43); before, 2 were enough. The Final Answer Set is never empty and is smaller than the Global Item Set.
- **D4. Injected randomness.** The random source is a parameter, so runs can be reproduced.
- **D5. Turns.** At least 2 players. Main turns go from position 1 to N and then around again, skipping eliminated players. Before, they never went around. Each player gives at most one Final Answer.
- **D6. Exactly one winner.** A correct answer wins and ends the match. An incorrect answer eliminates. The last `Active` player wins at once, without answering.
- **D7. Ownership.** `final-answer` and `guess` decide outcomes, `turn-flow` runs the main turns, `sub-turn` runs the responses and `item-distribution` gives each set its items. The two configs hold no game rules. The client is position 1, or position 2 in the guessing response flow. The others are opponents acting at random.
- **D8. Test kinds.** Results, invalid input and precondition failures are listed separately.
- **D9. Subsets.** Every subset has at least one item, is smaller than the Global Item Set, and shares no item with another subset.
- **D10. Remaining Item Set.** It is what a partition leaves over, so all sets together match the Global Item Set. It is the one set that may be empty. A partition has at least one subset.
- **D11. Kinds of subset.** The Final Answer Set exists at most once and is what `final-answer` judges against. Each player has at most one Player Set, identified by position. New kinds follow D9 and D10.
- **D12. No drawing.** `item-collection` receives items; choosing them at random stays in `randomness`.
- **D13. One source of sets.** `final-answer` and `turn-flow` receive the partition instead of a loose Final Answer Set. The match does not own it.
- **D14. Response to a guess.** With no matching item the responder must skip. With one, they must show it. With several, they show exactly one of their choice. So a skip proves the responder holds none of the guessed items.
- **D15. Guess.** It has the same number of items as the Final Answer Set, distinct and from the Global Item Set. It may hold items of any set, including the guesser's own, so a player can bluff. This now holds for every guess, also the automatic ones used for testing.
- **D16. Choice is an input.** The responder's choice is given to `guessing-response`, which only checks it.
- **D17. Response order.** The player after the guesser responds first, then the next ones, going around once. With 3 players, if player 2 guesses, the order is 3, 1. Before, it was always from position 1 to N.
- **D18. End of a guessing round.** The first shown item ends it; otherwise it ends after the last player who must respond. It has no winner, loser or elimination.
- **D19. Isolation.** In the isolated flows, guesses and Final Answers never meet. In a match they do, but a guess never changes a player's status, so it can never end the match.
- **D20. One flow per scenario.** In `isolated-config` the client chooses `FinalAnswer`, `GuessingResponse` or `Guess`. The first has only the Final Answer Set. The other two have it and every Player Set. In `connected-config` there is no flow to choose: a scenario is a whole match.
- **D21. Player Sets.** Every player gets the same number of random items, from what the Final Answer Set leaves. All the sets must fit in the Global Item Set; what is left is the Remaining Item Set.
- **D22. Automatic guess.** In the guessing response flow, position 1 guesses random items of the whole Global Item Set. Before, nobody owned the guess and its size was a setting.
- **D23. Moves.** The client's moves come from functions they provide. In a match, one picks the main action of each turn and the other gives the responses. Opponents act at random among allowed moves.
- **D24. Names say their flow.** A function that belongs to one flow carries that flow's name. What several flows use has a neutral name.
- **D25. Action and move.** The action is the step a player takes, and the move is what they submit for it. Every action takes exactly one allowed move. Allowed does not mean correct: an incorrect Final Answer is allowed and loses.
- **D26. Main and chained.** A player picks one main action on their turn: a guess or a Final Answer. A chained action only happens because another action requires it. A kind of action is always one or the other.
- **D27. Sub turn.** A chained action is required from every player except the one whose action requires it, eliminated players included. The main turn waits.
- **D28. Active and passive.** Several allowed moves make an `ActiveAction`, exactly one a `PassiveAction`. This is counted each time, never stored in the kind. No rule treats the two differently, but both names are defined so that whoever implements the game, a human or an AI agent, considers the idea.
- **D29. Own moves.** A player still in the match always submits their own move, even in a `PassiveAction`. It keeps the game interactive, and it does not reveal that they had only one option.
- **D30. Eliminated players.** They can stay and watch, but do no main action. They still respond to guesses, because they hold items the others need to rule out. The engine submits the response, picked at random among the allowed ones.
- **D31. No hints from the engine.** The engine never tells the others whether an action was active or passive. It takes the same step with one allowed move or several, so its speed reveals nothing.
- **D32. Each module checks its own moves.** `action` never looks inside a move, so a new kind of action needs no change there.
- **D33. Not an action.** The automatic win of the last remaining player is not an action, because nobody submits a move.
- **D34. Vocabulary at the end.** The new terms were defined in the modules during the delivery, and then reviewed and added to `vocabulary.md`. This interaction follows it. "Global Item Set" is always written in full, also in the reasons of errors. A Final Answer is "incorrect", not "wrong". One play of the game is a "match".
- **D35. Guess and Final Answer.** Both are main actions with the same number of items and the same item checks. But a guess only asks about items, so nobody wins, loses or is eliminated, even when the guessed items happen to be the same as the items of the Final Answer Set. To win with them, the player must give them as their Final Answer on a later turn. A player can guess again on a later turn.
- **D36. One shown item per guess.** A guess gets back one shown item, or nothing when everyone skips.
- **D37. Everyone skips.** It happens when no other player holds a guessed item: the items are in the Final Answer Set, the guesser's own Player Set, the Remaining Item Set, or a mix of them. The engine never says which, and the other players cannot tell from that guess alone. The guesser can deduce that these are the items of the Final Answer Set only if they hold none of them and the Remaining Item Set is empty.
- **D38. Who knows what.** Everyone, including eliminated players who watch, knows who guessed, which items, who skipped and who showed an item. Only the guesser and the player who showed it know which item it was. Only the player who showed it knows whether they could have shown another, because one guess must not give information about a second item.
- **D39. `Hidden`.** Everyone else sees `Hidden` instead of the shown item. With only 1 item to guess they can deduce it, and the engine still hides it.
- **D40. Checked before anyone responds.** `guess` checks its own move first, as `final-answer` and `guessing-response` do. `guessing-response` trusts the guess it receives.
- **D41. One-way dependency.** As an action, a guessing response needs a guess action first. In the modules, `guess` uses `guessing-response`, and `guessing-response` does not use `guess`.
- **D42. Nobody is left out.** An outcome needs a response from every other player, eliminated or not, up to the first shown item.
- **D43. Smallest game.** The Global Item Set has at least 3 items: one for the Final Answer Set, and one for the Player Set of each of 2 players. With only 2, at least one player would hold nothing. `item-collection` checks it for every flow, even when there are no Player Sets.
- **D44. Picking needs 2 items.** While the Player Sets are distributed, as few as 2 items can be left to pick from. So `randomness` has its own minimum, one item to pick and one to leave, instead of the one of the Global Item Set.
- **D45. One guess, two sides.** The guessing response flow and the guess flow play the same guess, with the same steps. Position 1 always guesses. In the first flow the client responds as position 2, so it is always asked first. In the second the client guesses.
- **D46. One guess per scenario.** In the two isolated guess flows, the scenario finishes after the response: when an item is shown, or when everyone has skipped.
- **D47. The round collects, `guess` decides.** The round of `sub-turn` only keeps who responded what. `guess` says who must respond and gives the outcome, so the shown item is never kept twice.
- **D48. A tester sees more than a player.** Every report has the full outcomes and what each player sees of them. In the isolated flows, `clientAnswerFor` and `clientGuessFor` also receive the sets, so a test can aim. In `connected-config` the client only gets what a player may know, but a test with a fixed random source still knows the sets.
- **D49. Names of the configs.** `isolated-config` tests one action on its own, and `connected-config` plays a whole match.
- **D50. Two kinds of turn.** The main turns stay in `turn-flow` and only end with a winner. The responses to a guess are in `sub-turn` and end at the first shown item or after the last player. One module had two different ends before.
- **D51. One match for both configs.** In the isolated Final Answer flow nobody gets a second turn, because an answer wins or eliminates. So it is the same match, and the rule of who wins is written only once. Its functions now have neutral names, such as `startMatch` (see D24).
- **D52. Picking the main action.** On their turn a player picks a guess or a Final Answer, and then the turn passes to the next player, who picks again. Any other pick raises `InvalidMainAction` and changes nothing.
- **D53. The main turn waits.** While the others respond to a guess, no main action is possible. For eliminated players the engine responds at once, so the match only waits for players who are still in it.
- **D54. Only a winner ends a match.** There is no limit of turns. A match where nobody ever gives a Final Answer would never end.
- **D55. Who sees a Final Answer.** Everyone sees who gave it, its items and whether it was correct, but never which items were incorrect. The Final Answer Set stays secret, also for eliminated players, until there is a winner. Then everyone sees it.
- **D56. What a player knows.** The match keeps every finished turn, and `matchSeenBy` gives each player only what they may know of it. The client of `connected-config` decides with that. The engine gives the facts, and the deductions are up to the player.
- **D57. Random opponents.** They act at random, like the most basic human opponent, and remember nothing. On each turn they give a Final Answer 1 time in 5 on average, and guess the other times, so every match ends. A smarter opponent, such as an AI bot for offline games, can come later.
- **D58. Distributing the items has its own file.** Today only the two configs use it, so it is next to them in `config`. But it decides what each player holds, so a real match will need it too, and then the file can move out as it is. `item-collection` defines the sets, and `item-distribution` gives them their items. It is not called "dealing", because that is a card word and can also mean "handling". For the same reason, sizes that do not fit now say "not enough items for every set".
- **D59. The configs do not use each other.** They share only `item-distribution` and the game modules. The loop of the scale runs is written in both, so either config can be removed without touching the other.
- **D60. A module may have more than one file.** Each file has its own responsibility and test cases. `turn` has `turn-flow`, the main turns, and `sub-turn`, the responses to a guess. `config` has `isolated-config`, `connected-config` and `item-distribution`: what prepares and runs the tests. `turn` is not part of `config`, because it holds the rules of the match.

Deliberately left out: a smarter opponent, longer chains of actions, unequal Player Sets, scoring, player names and data, item identity, and presentation.
