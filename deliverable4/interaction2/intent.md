# Interaction 2: intent

## 1. Goal

Give the game a real turn mechanism: a small blueprint that every type of turn follows, and `SequentialMainTurn`, "I go, you go", as the first type.

## 2. Priorities

1. The blueprint first, as `action` was in delivery 3. The Engine Wrapper will only use the blueprint, so a new turn type will not change it.
2. Then "I go, you go", with random positions and what happens when the time runs out.
3. Then a review of the files, before the wrapper uses them. `turn-flow` did three jobs, and `sub-turn` had rules that belong to the guess, so both were split.
4. More main actions will come, so `main-turn` and `match` must not know any action by name.
5. The match had to be played exactly as before. That was the test of both the blueprint and the new files.
6. Everything that only "we go" needs waits until it is built.

## 3. Modules

`turn-flow` of interaction 1 no longer exists. Its content is now in `match`, `main-turn` and `sequential-main-turn`.

Where a file of `config` says that "the next delivery" must review something, it means this one.

| Module | Change | Responsibility |
|---|---|---|
| `match` | Created, from `turn-flow`. New: random positions, a finished turn says whose turn it was, a lost turn is kept too, and a match starts with a list of its main actions. "The last player left wins" comes from `final-answer` | The players, their statuses and the finished turns, when a match is over, and what each player may know of it. |
| `turn`: `turn` | Created | What every turn has in common: who must act now, what happens with a move, when the turn is over, and what comes next. It sends each move to the main turn or to the open sub turn. |
| `turn`: `main-turn` | Created, from `turn-flow`. New: the available main actions, a main turn that is lost, and no action known by name | Plays one main action of any kind: checks its move, waits for its sub turn if it has one, and applies its outcome to the match. |
| `turn`: `sequential-main-turn` | Created. The turn order comes from `turn-flow` and `sub-turn` | `SequentialMainTurn`: one player must act, their move is resolved at once, and then the next player must act. |
| `turn`: `sub-turn` | Modified: it works for any chained action, and it receives the order of the players | The other players do a chained action, one at a time, until a move ends it or everyone has acted. |
| `action` | Modified: a main action gives four functions and a chained action gives three, and two rules mention the time running out | What every action has in common: who must act, who submits the move, whether there is a choice, and which action is required next. |
| `guessing-response` | Modified: it says that a `Show` ends the sub turn, which was a rule of `sub-turn` | How a player may respond to a guess, and which response ends the sub turn. |
| `guess` | Modified: it gives the four functions of a main action, and has its own cases in a match. Its responses are now a `PlayerMove` | The guess, its outcome, what it does to the match, and who knows what about it. |
| `randomness` | Modified: it can also put a list in random order. How it picks items did not change | Picks distinct items at random from the Global Item Set, and puts a list in random order. |
| `config`: `isolated-config`, `connected-config` | Modified: they play through `turn`, and say which main actions their match has. What they test did not change | As in interaction 1. |
| `final-answer` | Modified: it gives the four functions of a main action, and has its own cases in a match. Checking an answer and judging it are now two functions | Whether a Final Answer is correct, and what it does to the match. |
| `item-collection` | Only the names of the files it mentions | As in interaction 1. |
| `config`: `item-distribution` | Unchanged | As in interaction 1. |

## 4. Decisions

New rules:

- **D66. A blueprint for turns.** Every turn answers the same questions: who must act now, what happens with a move, what happens when the time runs out, and what comes next. A `TurnType` gives the answers as four functions, and whoever runs a match only uses the functions of `turn`. The turn type receives everything it needs to play a move, also when it says what comes next, because in "we go" a move can be waiting.
- **D67. Turn types.** `SequentialMainTurn` is "I go, you go". `SimultaneousMainTurn`, "we go", is only a name for now. A turn type is only about the main turns, and its name says so, because the sub turn is the same in all of them.
- **D68. Who must act is a list.** Even in a sequential turn, where it has one player. A move from anyone else raises `InvalidActor`. The list of a match is empty only when the match is over.
- **D69. Random positions.** When a match starts, each player gets a random position, and position 1 plays first. The rules only see positions. Who has which one is kept outside, by the wrapper.
- **D70. Available main actions.** The main turn is always for main actions, and the player picks one of those available to them. Today all the main actions of the match always are. A later condition can disable one, and the main turn stays the same.
- **D71. Time limits.** Optional: one for the main turn and one for each response, with the same value by default. The rules have no clock: whoever keeps the match measures the time and says when it ran out. The time of the guesser stops while the others respond, and an invalid move does not start the time again.
- **D72. Time runs out in a main turn.** The player only loses that turn, and everyone sees it.
- **D73. Time runs out in a response.** The engine responds for the player with a random allowed response, as for an eliminated player. It never skips for a player who has a guessed item. The others see it like any other response.
- **D74. No passing.** A player leaves the list by acting or because the time ran out, never on purpose. After an invalid move, they can try again until the time runs out.
- **D75. Responses are always sequential.** In every turn type, because not going first is an advantage: if someone before you shows an item, you do not have to show anything. So there is one `sub-turn` file, and no sequential version of it.
- **D76. Players who never act.** With time limits, their turns run out and the match goes on. If everyone does it, the match never ends. This is accepted for now.
- **D77. Priority, for "we go" later.** When all the hidden moves are in, they are resolved one at a time in priority order, so a match still has exactly one winner. A priority condition also decides who responds to a guess first. The conditions are not defined yet. In a sequential turn, the turn order is already the priority. What to do with a move that arrives too late is also left for then, because the same player may already have to act again.
- **D78. The match has its own module.** `match` holds the players, the finished turns and what each player sees. It does not decide what a move does, or who is next.
- **D79. What a main action does, and when.** `main-turn` applies a main action to the match, and that is the same in every turn type. The turn type says who must act, when a move is resolved, and who is next.
- **D80. One sub turn for any chained action.** A chained action says which moves are allowed, checks them, and says which ones end the sub turn early. `sub-turn` does the rest: one player at a time, and the engine acts for eliminated players. It is tested with a made-up action, as `action` is, because today the guessing response is the only real one.
- **D81. The sub turn receives its order.** Today the turn type gives the order after the guesser. In "we go", a priority condition can give another one, with no change in `sub-turn`.
- **D82. A main action explains itself.** Its kind says how its move is checked, what its outcome is, which status its player has after it, and what the others may see. `main-turn` and `match` only ask these four questions, so a new main action is a new module and one more name in the list of a match. Before, `main-turn` treated every action that was not a guess as a Final Answer, so a forgotten step could eliminate a player.
- **D83. A match says which main actions it has.** They are given when the match starts. Today a config gives them, and later the wrapper will. An action that is not in the list raises `InvalidMainAction`: "this main action is not available".
- **D84. What a main action can change.** It can have an outcome, ask the others for a chained action, and change the status of its own player. One that changes something else, such as who holds an item, needs a new rule first, because the sets of a match never change today. The same goes for one whose move must stay hidden, because today only an outcome can be.
- **D85. The last player left wins.** This is a rule of `match`, not of `final-answer`, because any main action could eliminate a player.

Changed rules:

- **D5. Turns.** At least 2 players, each with a random position (see D69). Main turns go from position 1 to N and then around again, skipping eliminated players. Each player gives at most one Final Answer.
- **D7. Ownership.** `final-answer` and `guess` decide outcomes and the status after them, `main-turn` applies them to the match, `sub-turn` runs the responses, `turn` checks who can act, and `item-distribution` gives each set its items. The two configs hold no game rules. The client is position 1, or position 2 in the guessing response flow. The others are opponents acting at random.
- **D13. One source of sets.** `final-answer` and `guess` receive the partition instead of a loose Final Answer Set. The match does not own it.
- **D18. End of a guessing round.** The first shown item ends it; otherwise it ends after the last player who must respond. It has no winner, loser or elimination. `guessing-response` says that a `Show` ends it, and `sub-turn` applies it.
- **D29. Own moves.** A player still in the match submits their own move, even in a `PassiveAction`. It keeps the game interactive, and it does not reveal that they had only one option. The only exception is a response whose time ran out (see D73).
- **D47. The sub turn collects, the main action decides.** `sub-turn` only keeps who submitted which move, and `guess` gives the outcome from them, so the shown item is never kept twice. `action` says who must respond.
- **D50. Two kinds of turn.** The main turns are in `main-turn`, and only a winner ends them. The turns in which the others respond are in `sub-turn`, and they end at the first shown item or after the last player.
- **D52. Picking the main action.** On their turn a player picks one of the main actions of the match, today a guess or a Final Answer, and then the turn passes to the next player, who picks again. Any other pick raises `InvalidMainAction` and changes nothing.
- **D53. The main turn waits.** While the others respond to a guess, no main action is possible. The engine responds at once for eliminated players, so the match only waits for players who are still in it, and for no longer than their time limit if there is one.
- **D54. Only a winner ends a match.** There is no limit of turns. A match where nobody ever gives a Final Answer never ends, with or without time limits (see D76).
- **D60. A module may have more than one file.** Each file has its own responsibility and test cases. `turn` has `turn`, `main-turn`, `sequential-main-turn` and `sub-turn`. `config` has `isolated-config`, `connected-config` and `item-distribution`: what prepares and runs the tests. `turn` is not part of `config`, because it holds the rules of the match.
- **D61. Engine rules and testing only.** `match` and `turn` hold only engine rules, and this interaction reviewed how the turns work. `item-distribution` holds engine rules in their simplest form, which will be reviewed with the game settings. `isolated-config` and `connected-config` are only for testing. They play through `turn`, as the engine will. But `connected-config` also starts the match and asks for each move, and the engine will need its own way to do both. The engine rules have their own test cases outside the two configs, so removing the configs does not lose them.
- **D63. A move gives a new match.** No rule function changes what it receives: a move returns a new match, and the one passed in stays as it was. So a move can be tried without spoiling the match, and an invalid move cannot leave it half changed. Of the 74 rule functions, 55 are pure, and the other 19 only take a random number, which is passed in. In delivery 3, 37 of 50 were pure.

Rules carried over, unchanged. D1 to D60 have the wording of delivery 3, so "before" means an earlier step of it:

- **D1. Exact answer.** One attempt. A correct answer has the same size as the Final Answer Set and every correct item. Order is ignored.
- **D2. Invalid answers are errors.** An answer that is empty, has a duplicate, has a different size, or has an item not in the Global Item Set raises `InvalidFinalAnswer`, changes no state and eliminates no one.
- **D3. Collections.** Items are plain numbers. The Global Item Set has at least 3 items (see D43); before, 2 were enough. The Final Answer Set is never empty and is smaller than the Global Item Set.
- **D4. Injected randomness.** The random source is a parameter, so runs can be reproduced.
- **D6. Exactly one winner.** A correct answer wins and ends the match. An incorrect answer eliminates. The last `Active` player wins at once, without answering.
- **D8. Test kinds.** Results, invalid input and precondition failures are listed separately.
- **D9. Subsets.** Every subset has at least one item, is smaller than the Global Item Set, and shares no item with another subset.
- **D10. Remaining Item Set.** It is what a partition leaves over, so all sets together match the Global Item Set. It is the one set that may be empty. A partition has at least one subset.
- **D11. Kinds of subset.** The Final Answer Set exists at most once and is what `final-answer` judges against. Each player has at most one Player Set, identified by position. New kinds follow D9 and D10.
- **D12. No drawing.** `item-collection` receives items; choosing them at random stays in `randomness`.
- **D14. Response to a guess.** With no matching item the responder must skip. With one, they must show it. With several, they show exactly one of their choice. So a skip proves the responder holds none of the guessed items.
- **D15. Guess.** It has the same number of items as the Final Answer Set, distinct and from the Global Item Set. It may hold items of any set, including the guesser's own, so a player can bluff. This now holds for every guess, also the automatic ones used for testing.
- **D16. Choice is an input.** The responder's choice is given to `guessing-response`, which only checks it.
- **D17. Response order.** The player after the guesser responds first, then the next ones, going around once. With 3 players, if player 2 guesses, the order is 3, 1. Before, it was always from position 1 to N.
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
- **D48. A tester sees more than a player.** Every report has the full outcomes and what each player sees of them. In the isolated flows, `clientAnswerFor` and `clientGuessFor` also receive the sets, so a test can aim. In `connected-config` the client only gets what a player may know, but a test with a fixed random source still knows the sets.
- **D49. Names of the configs.** `isolated-config` tests one action on its own, and `connected-config` plays a whole match.
- **D51. One match for both configs.** In the isolated Final Answer flow nobody gets a second turn, because an answer wins or eliminates. So it is the same match, and the rule of who wins is written only once. Its functions now have neutral names, such as `startMatch` (see D24).
- **D55. Who sees a Final Answer.** Everyone sees who gave it, its items and whether it was correct, but never which items were incorrect. The Final Answer Set stays secret, also for eliminated players, until there is a winner. Then everyone sees it.
- **D56. What a player knows.** The match keeps every finished turn, and `matchSeenBy` gives each player only what they may know of it. The client of `connected-config` decides with that. The engine gives the facts, and the deductions are up to the player.
- **D57. Random opponents.** They act at random, like the most basic human opponent, and remember nothing. On each turn they give a Final Answer 1 time in 5 on average, and guess the other times, so every match ends. A smarter opponent, such as an AI bot for offline games, can come later.
- **D58. Distributing the items has its own file.** Today only the two configs use it, so it is next to them in `config`. But it decides what each player holds, so a real match will need it too, and then the file can move out as it is. `item-collection` defines the sets, and `item-distribution` gives them their items. It is not called "dealing", because that is a card word and can also mean "handling". For the same reason, sizes that do not fit now say "not enough items for every set".
- **D59. The configs do not use each other.** They share only `item-distribution` and the game modules. The loop of the scale runs is written in both, so either config can be removed without touching the other.
- **D62. Functional core, imperative shell.** The rules are pure functions over plain records: they receive what they need, return the result, and change nothing they receive. One stateful wrapper around them holds the match. No module is the wrapper yet: the two test configs do its job. The [engine purity map](https://claude.ai/artifact/CHFFe3GpRSnx7yfHDdyga9#layers) shows where the state was at the end of delivery 3.
- **D64. Copies.** Changing a copy never changes the original, or the other way around. This prevents accidental changes. Protection against hacking is left out for now.
- **D65. Order.** A list always keeps the order in which it was made, because a random number picks a place in the list, not an item. Otherwise the same random numbers could give a different match. Order still does not matter when items are compared.

Deliberately left out: telling a player which main actions are available, the clock and the settings of the time limits, which belong to the Engine Wrapper, everything only "we go" needs, players who leave a match, a smarter opponent, longer chains of actions, unequal Player Sets, scoring, player names and data, item identity, and presentation.
