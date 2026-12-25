# Interaction 3: intent

## 1. Goal

Give the Engine a door: a client starts a game from its settings, sends moves and asks for views, all through one stateful `GameSession`. The rules inside stay pure.

## 2. Priorities

1. The settings first, like Lego blocks. A client can take a game that is ready to play, change some blocks, or choose every one.
2. Then the session, in small steps: a whole match, then the time limits, and then one action on its own.
3. More actions will come, also from a client. So the session names no action, and every error about a move follows one contract.
4. A match had to be played exactly as without the session. That was the test of the shell.
5. The two configs play through the session in the next interaction, not in this one.

## 3. Modules

| Module | Change | Responsibility |
|---|---|---|
| `game-session` | Created | Plays one game for a client: starts it, keeps its state, applies the moves and the time limits, and gives each player their own view. |
| `game-settings` | Created | What a client chooses before a game starts, two games ready to play, and which settings are refused. |
| `item-distribution` | Moved out of `config`. New: at most 8 players. The number of players is now checked first | Draws the Final Answer Set and gives each player a Player Set, from the set sizes. |
| `match` | Modified: the view of a player also has the available main actions and the open sub turn. `availableMainActions` comes from `main-turn` | The players, their statuses and the finished turns, when a match is over, and what each player may know of it. |
| `action` | Modified: `InvalidMove`, two more things that a main action gives, and a check that an action is complete | What every action has in common: who must act, who submits the move, whether there is a choice, and which action is required next. |
| `guess`, `final-answer` | Modified: they say whether they can end a match, and can pick a random move. Their error is an `InvalidMove` | As in interaction 2. |
| `guessing-response`, `turn`: `turn` | Modified: only their error, which is an `InvalidMove` | As in interaction 2. |
| `turn`: `main-turn` | Modified: its error is an `InvalidMove`, and `availableMainActions` moved to `match` | As in interaction 2. |
| `turn`: `sequential-main-turn`, `sub-turn` | Unchanged | As in interaction 2. |
| `item-collection`, `randomness` | Unchanged | As in interaction 1. |
| `config`: `isolated-config`, `connected-config` | Only the maximum of 8 players, and what the Engine now does on its own | As in interaction 1. |

`vocabulary.md` has a new section about the game session. `CLAUDE.md` no longer names `item-distribution` as a file of `config`, and says `GameSession` instead of "the wrapper".

## 4. Decisions

New rules:

- **D86. One session, one game.** `GameSession` was called the Engine Wrapper in the plans. It is the only part of the Engine that keeps state, and the only place where the match is replaced. One session holds a whole match or an isolated game. To play another one, the client starts another session. The name says that it is stateful: a session starts, remembers what happened, and ends.
- **D87. Settings like Lego blocks.** The client that starts the game chooses them. `completeGame` gives all the blocks, ready to play, and the client can change any of them. For now it is the shortest whole match: 2 items for each player, 2 in the Final Answer Set, and no time limit. With 4 players, that is 10 items. The total follows the other sizes, so nothing is left over, unless the client gives a total too.
- **D88. A client can add main actions.** It gives its own kind, with a chained action if it needs one, and no file of the Engine changes. An incomplete action is refused before the game starts. Its functions receive every set of items, so it must come from whoever builds the game, not from a player. A chained action that requires another one is refused, because it would be ignored.
- **D89. From 2 to 8 players.** Any other number is refused with a reason, in the scale runs too. The number of items has no maximum for now.
- **D90. Players are only an ID.** The client gives one for each player, such as a UUID, and the session only checks that they are different. Views show positions, never the ID of another player. The client can ask for the position of an ID.
- **D91. When a time limit is applied.** The session has no timer: the current time is passed in, like the random numbers. Every move and every view first checks whether the time has ended, so asking for a view can change the match. A move that arrives at that moment or later is too late. The next player gets their full time from the call that noticed it, so nobody loses a turn before it could be seen.
- **D92. `InvalidMove`.** It is the generic error about a move, and its contract is to give a reason. Each action keeps its own, more specific error, such as `InvalidGuess`, which follows the contract and can say more. The session only looks for `InvalidMove`, so it understands errors that it does not know. Any other error is a mistake in the code of an action, and it is not hidden.
- **D93. What a move gives back.** A valid move gives the new view of the player who sent it. An invalid one gives the reason, and the match stays as it was.
- **D94. While the others respond.** Everyone sees the main action, its move, who has responded and who must respond now, but not what they responded. Before, a player who had to respond could not see the guess in their view. For a guess nothing new is hidden, but in a vote the last players would know how the others voted.
- **D95. An isolated game.** One main action on its own, as a tutorial for players or to test a new action. It works for any action, also one that a client added. The client does the main action, or is the first who must respond to it, and the Engine plays the others at random. It always ends after one main turn. By default it has the smallest sizes, 2 players and 3 items, and no time limit. When it is over, the client sees every set of items. In a whole match nobody ever does.
- **D96. Somebody must be able to win.** A whole match needs at least one main action that can end it, so one with only guesses is refused. An isolated game does not need it.
- **D97. What "client" means.** Whoever uses the Engine, for one or more players. The test configs are one more client.

Changed rules:

- **D7. Ownership.** `final-answer` and `guess` decide outcomes and the status after them, `main-turn` applies them to the match, `sub-turn` runs the responses, `turn` checks who can act, `item-distribution` gives each set its items, `game-settings` checks what the client chose, and `game-session` keeps the game. The two configs hold no game rules. In them, the client is position 1, or position 2 in the guessing response flow, and the others are opponents acting at random.
- **D58. Distributing the items is its own module.** Until now `item-distribution` was next to the two configs, because only they used it. A real match needs it too, so it moved out of `config`. `item-collection` defines the sets, and `item-distribution` gives them their items. It is not called "dealing", because that is a card word and can also mean "handling". For the same reason, sizes that do not fit say "not enough items for every set".
- **D60. A module may have more than one file.** Each file has its own responsibility and test cases. `turn` has `turn`, `main-turn`, `sequential-main-turn` and `sub-turn`. `config` has `isolated-config` and `connected-config`, which prepare and run the tests.
- **D61. Engine rules and testing only.** Only the two files of `config` are for testing. Everything else belongs to the Engine and has its own test cases, so removing the configs does not lose any rule. Today the configs still start their matches and ask for each move on their own. The next interaction makes them play through `game-session`.
- **D62. Functional core, imperative shell.** The rules are pure functions over plain records: they receive what they need, return the result, and change nothing they receive. `game-session` is the stateful shell around them (see D86). The [engine purity map](https://claude.ai/artifact/CHFFe3GpRSnx7yfHDdyga9#layers) shows where the state was at the end of delivery 3.
- **D63. A move gives a new match.** No rule function changes what it receives: a move returns a new match, and the one passed in stays as it was. So a move can be tried without spoiling the match, and an invalid move cannot leave it half changed. Of the 86 rule functions, 65 are pure, and the other 21 only take a random number, which is passed in. Outside the rules, `game-session` has 13 functions, and only 5 of them change the session they receive.
- **D69. Random positions.** When a match starts, each player gets a random position, and position 1 plays first. The rules only see positions. `game-session` keeps who has which one. In an isolated game the positions are not random, because they follow the role of the client.
- **D71. Time limits.** Optional: one for the main turn and one for each response, with the same value by default. The rules have no clock: `game-session` compares the times and says when one ran out (see D91). The time of the guesser stops while the others respond, and an invalid move does not start the time again.
- **D82. A main action explains itself.** Its kind says how its move is checked, what its outcome is, which status its player has after it, what the others may see, whether it can end a match, and how to pick a random move. The other modules only ask these questions, so a new main action is a new module and one more name in the list of a match.
- **D83. A match says which main actions it has.** They are given when the match starts, and come from the game settings. An action that is not in the list raises `InvalidMainAction`: "this main action is not available". Every player sees the list.

Rules carried over, unchanged. They have the wording of the step in which they were written, so "today" and "before" mean that step:

- **D1. Exact answer.** One attempt. A correct answer has the same size as the Final Answer Set and every correct item. Order is ignored.
- **D2. Invalid answers are errors.** An answer that is empty, has a duplicate, has a different size, or has an item not in the Global Item Set raises `InvalidFinalAnswer`, changes no state and eliminates no one.
- **D3. Collections.** Items are plain numbers. The Global Item Set has at least 3 items (see D43); before, 2 were enough. The Final Answer Set is never empty and is smaller than the Global Item Set.
- **D4. Injected randomness.** The random source is a parameter, so runs can be reproduced.
- **D5. Turns.** At least 2 players, each with a random position (see D69). Main turns go from position 1 to N and then around again, skipping eliminated players. Each player gives at most one Final Answer.
- **D6. Exactly one winner.** A correct answer wins and ends the match. An incorrect answer eliminates. The last `Active` player wins at once, without answering.
- **D8. Test kinds.** Results, invalid input and precondition failures are listed separately.
- **D9. Subsets.** Every subset has at least one item, is smaller than the Global Item Set, and shares no item with another subset.
- **D10. Remaining Item Set.** It is what a partition leaves over, so all sets together match the Global Item Set. It is the one set that may be empty. A partition has at least one subset.
- **D11. Kinds of subset.** The Final Answer Set exists at most once and is what `final-answer` judges against. Each player has at most one Player Set, identified by position. New kinds follow D9 and D10.
- **D12. No drawing.** `item-collection` receives items; choosing them at random stays in `randomness`.
- **D13. One source of sets.** `final-answer` and `guess` receive the partition instead of a loose Final Answer Set. The match does not own it.
- **D14. Response to a guess.** With no matching item the responder must skip. With one, they must show it. With several, they show exactly one of their choice. So a skip proves the responder holds none of the guessed items.
- **D15. Guess.** It has the same number of items as the Final Answer Set, distinct and from the Global Item Set. It may hold items of any set, including the guesser's own, so a player can bluff. This now holds for every guess, also the automatic ones used for testing.
- **D16. Choice is an input.** The responder's choice is given to `guessing-response`, which only checks it.
- **D17. Response order.** The player after the guesser responds first, then the next ones, going around once. With 3 players, if player 2 guesses, the order is 3, 1. Before, it was always from position 1 to N.
- **D18. End of a guessing round.** The first shown item ends it; otherwise it ends after the last player who must respond. It has no winner, loser or elimination. `guessing-response` says that a `Show` ends it, and `sub-turn` applies it.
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
- **D29. Own moves.** A player still in the match submits their own move, even in a `PassiveAction`. It keeps the game interactive, and it does not reveal that they had only one option. The only exception is a response whose time ran out (see D73).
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
- **D47. The sub turn collects, the main action decides.** `sub-turn` only keeps who submitted which move, and `guess` gives the outcome from them, so the shown item is never kept twice. `action` says who must respond.
- **D48. A tester sees more than a player.** Every report has the full outcomes and what each player sees of them. In the isolated flows, `clientAnswerFor` and `clientGuessFor` also receive the sets, so a test can aim. In `connected-config` the client only gets what a player may know, but a test with a fixed random source still knows the sets.
- **D49. Names of the configs.** `isolated-config` tests one action on its own, and `connected-config` plays a whole match.
- **D50. Two kinds of turn.** The main turns are in `main-turn`, and only a winner ends them. The turns in which the others respond are in `sub-turn`, and they end at the first shown item or after the last player.
- **D51. One match for both configs.** In the isolated Final Answer flow nobody gets a second turn, because an answer wins or eliminates. So it is the same match, and the rule of who wins is written only once. Its functions now have neutral names, such as `startMatch` (see D24).
- **D52. Picking the main action.** On their turn a player picks one of the main actions of the match, today a guess or a Final Answer, and then the turn passes to the next player, who picks again. Any other pick raises `InvalidMainAction` and changes nothing.
- **D53. The main turn waits.** While the others respond to a guess, no main action is possible. The engine responds at once for eliminated players, so the match only waits for players who are still in it, and for no longer than their time limit if there is one.
- **D54. Only a winner ends a match.** There is no limit of turns. A match where nobody ever gives a Final Answer never ends, with or without time limits (see D76).
- **D55. Who sees a Final Answer.** Everyone sees who gave it, its items and whether it was correct, but never which items were incorrect. The Final Answer Set stays secret, also for eliminated players, until there is a winner. Then everyone sees it.
- **D56. What a player knows.** The match keeps every finished turn, and `matchSeenBy` gives each player only what they may know of it. The client of `connected-config` decides with that. The engine gives the facts, and the deductions are up to the player.
- **D57. Random opponents.** They act at random, like the most basic human opponent, and remember nothing. On each turn they give a Final Answer 1 time in 5 on average, and guess the other times, so every match ends. A smarter opponent, such as an AI bot for offline games, can come later.
- **D59. The configs do not use each other.** They share only `item-distribution` and the game modules. The loop of the scale runs is written in both, so either config can be removed without touching the other.
- **D64. Copies.** Changing a copy never changes the original, or the other way around. This prevents accidental changes. Protection against hacking is left out for now.
- **D65. Order.** A list always keeps the order in which it was made, because a random number picks a place in the list, not an item. Otherwise the same random numbers could give a different match. Order still does not matter when items are compared.
- **D66. A blueprint for turns.** Every turn answers the same questions: who must act now, what happens with a move, what happens when the time runs out, and what comes next. A `TurnType` gives the answers as four functions, and whoever runs a match only uses the functions of `turn`. The turn type receives everything it needs to play a move, also when it says what comes next, because in "we go" a move can be waiting.
- **D67. Turn types.** `SequentialMainTurn` is "I go, you go". `SimultaneousMainTurn`, "we go", is only a name for now. A turn type is only about the main turns, and its name says so, because the sub turn is the same in all of them.
- **D68. Who must act is a list.** Even in a sequential turn, where it has one player. A move from anyone else raises `InvalidActor`. The list of a match is empty only when the match is over.
- **D70. Available main actions.** The main turn is always for main actions, and the player picks one of those available to them. Today all the main actions of the match always are. A later condition can disable one, and the main turn stays the same.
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
- **D84. What a main action can change.** It can have an outcome, ask the others for a chained action, and change the status of its own player. One that changes something else, such as who holds an item, needs a new rule first, because the sets of a match never change today. The same goes for one whose move must stay hidden, because today only an outcome can be.
- **D85. The last player left wins.** This is a rule of `match`, not of `final-answer`, because any main action could eliminate a player.

Deliberately left out: playing the two configs through the session, everything only "we go" needs, names and other data of players, players who leave a game, protection against hacking, a smarter opponent, longer chains of actions, a turn type added by a client, unequal Player Sets, scoring, item identity, and presentation.
