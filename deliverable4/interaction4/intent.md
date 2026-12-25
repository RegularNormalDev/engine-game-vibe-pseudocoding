# Interaction 4: intent

## 1. Goal

One kind of game. A client builds any game from the blocks of `game-settings` and plays it with `game-session`: a whole match, a tutorial of one action, or a test of a new one. The two test configs are no longer needed, and they go away.

## 2. Priorities

1. The settings first. What only the isolated game could do had to become normal blocks before the configs could go.
2. Then the bots, because a tutorial, a test or a match offline needs somebody to play the other positions.
3. The scale runs had to stay, with one mechanism for every game instead of one for each action.
4. Nothing could be lost. The old configs and the new way had to play the same games, and each of the 70 test cases of the configs needed a place, or a reason to go away.
5. At the end, fewer folders: files about the same concept are now together.

## 3. Modules

| Module | Change | Responsibility |
|---|---|---|
| `bot` | Created. The random move was inside `game-session` | Picks a move for a bot, which is a player that the Engine plays. |
| `scale-run` | Created, only for testing. It takes the place of `config` | Plays the same game once for each combination of sizes, and reports how each one went. |
| `config` | Removed, with `isolated-config` and `connected-config`. They stay in interactions 1 to 3 | |
| `game`: `game-settings` | Modified: four new blocks, `botCount`, `chosenPositions`, `mainTurnLimit` and `showSetsAtEnd`. `isolatedGame` and the roles are gone, and one set of checks is used for every game | What a client chooses before a game starts, one game ready to play, and which settings are refused. |
| `game`: `game-session` | Modified: it lets the bots play in any game, and ends it at the limit of main turns | Plays one game for a client: starts it, keeps its state, applies the moves and the time limits, lets the bots play, and gives each player their own view. |
| `match` | Modified: a player who must respond now sees their allowed moves, and the open sub turn in a view is a copy | As in interaction 3. |
| `randomness` | Modified: `pickOneOf` and `isOneTimeIn` | Makes every random choice of the game. |
| `turn`: `sub-turn` | Modified: `allowedChainedMoves` | As in interaction 2. |
| `item`: `item-distribution` | Modified: one function checks all the sizes | As in interaction 3. |
| `action`: `action` | Modified: `automaticMove` picks with `randomness`, and the functions of an action that a client adds must be pure | As in interaction 3. |
| `action`: `guess` and `final-answer`; `turn`: `sequential-main-turn` | Only the text: a bot, and the limit of main turns | As in interaction 3. |
| `action`: `guessing-response`; `item`: `item-collection`; `turn`: `turn` and `main-turn` | Unchanged | As in interaction 3. |

The folders `game` and `item` are new, and `action` has three more files. Interaction 3 had one folder for each of those files, and `config`. Every file kept its name (see D109).

`vocabulary.md` has "bot" as a term, and no longer has the words of the configs. `CLAUDE.md` says that a module can go away when the user decides it, that files about the same concept share a folder, and its examples no longer name `config`.

## 4. Decisions

New rules:

- **D98. One kind of game.** The isolated game was a special type, with its own rules. What only it could do is now four blocks that any game can use: bots, a limit of main turns, chosen positions, and showing every set at the end. A tutorial or a test of a new action is only an example of settings.
- **D99. Bots.** The client chooses how many, from none, and in any game. So one client can play a whole match offline. Every game has at least one player of the client: a game with only bots is refused. A bot acts at once, so whoever must act is always a player of the client. If all of those are eliminated, the bots finish the match in that same call.
- **D100. A bot has its own module.** `bot` only picks a move, so `game-session` only keeps the state, and custom bots have a place later. It names no action.
- **D101. Everything random comes from `randomness`.** The other modules say what to choose from, and only pass the random source on. Before, `action` and `game-session` also picked on their own.
- **D102. Chosen positions.** Random positions are the fair choice for a match. For a tutorial, the client can choose the ones of its own players: position 1 plays first, and position 2 is the first who must respond. That replaces the two roles of the isolated game. The bots take the other positions.
- **D103. Every set at the end.** The client chooses if its players see all the sets when the game is over, to understand the outcome. In the complete game they do not.
- **D104. A client who never gets to act.** For example, only Final Answers, 1 main turn and position 2. It is accepted: it does no harm, and the settings only refuse a game that cannot start or would never end.
- **D105. Which responses are allowed.** The player who must respond now sees them, for any chained action. Nobody else does, because the list can tell what that player holds.
- **D106. Every player holds at least 1 item.** Also in a game with only Final Answers, where nobody held any before. So a Final Answer Set of 4 items with 2 players needs at least 6 items.
- **D107. One scale mechanism.** The settings say what to play, so the same run works for a guess, a response, only Final Answers, a whole match, or a new action. Only the sizes and the number of bots change from one game to the next.
- **D108. The test cases of the configs.** What they said about one rule was already tested by the module that owns it, such as the invalid guesses and the sizes. What they said about playing a game is now in `game-session`, `bot` and `scale-run`. The cases about flows that ignore the settings of others went away, because there are no flows.
- **D109. Files about the same concept share a folder.** With one folder for each, there would be 13. Now there are 8. `game` has what a client uses. `item` has the sets, and how they get their items. `action` has the blueprint and the actions that follow it, as `turn` already had. The others have one file: `match` and `randomness`, because several modules use them, `bot`, because custom bots can go there later, and `scale-run`, because it is only for testing.
- **D110. A view shares nothing with the match.** Everything in a view is a copy, so a player cannot change the match through it, also while the others respond. Until now, the main action of an open sub turn was not a copy.

Changed rules:

- **D5. Turns.** At least 2 players, each with a position (see D69). Main turns go from position 1 to N and then around again, skipping eliminated players. Each player gives at most one Final Answer.
- **D7. Ownership.** `final-answer` and `guess` decide outcomes and the status after them, `main-turn` applies them to the match, `sub-turn` runs the responses, `turn` checks who can act, `item-distribution` gives each set its items, `game-settings` checks what the client chose, `bot` picks the moves of the bots, `randomness` makes every random choice, and `game-session` keeps the game. `scale-run` holds no game rules.
- **D19. Guesses and Final Answers together.** A game can have only one of them. When it has both, a guess never changes a player's status, so it can never end the match.
- **D24. Names say their action.** A function that belongs to one action carries that action's name. What several actions use has a neutral name.
- **D43. Smallest game.** The Global Item Set has at least 3 items: one for the Final Answer Set, and one for the Player Set of each of 2 players. With only 2, at least one player would hold nothing.
- **D48. A tester sees more than a player.** The report of a scale run has every set, the full outcomes and what each player of the client sees. `clientMoveFor` also receives the sets, so a test can aim. In a real game, a client only decides with the view.
- **D56. What a player knows.** The match keeps every finished turn, and `matchSeenBy` gives each player only what they may know of it. The engine gives the facts, and the deductions are up to the player.
- **D57. How a bot plays.** At random, like the most basic human opponent, and it remembers nothing. On its main turn it picks an ending action, which today is only the Final Answer, 1 time in 5 on average, and another one the other times. So every match ends. It is a weak opponent: in 150 trial matches against 3 bots, a client who only guessed won 139, because the bots eliminated themselves. Custom bots, for example a smarter one, can come later.
- **D58. Distributing the items has its own file.** `item-collection` defines the sets, and `item-distribution` gives them their items. It is not called "dealing", because that is a card word and can also mean "handling". For the same reason, sizes that do not fit say "not enough items for every set".
- **D60. A module may have more than one file.** Each file has its own responsibility and test cases. Today `game`, `item`, `action` and `turn` do (see D109).
- **D61. Engine rules and testing only.** Only `scale-run` is for testing. Everything else belongs to the Engine and has its own test cases, so removing `scale-run` would not lose any rule. It plays through `game-session`, like any other client.
- **D63. A move gives a new match.** No rule function changes what it receives: a move returns a new match, and the one passed in stays as it was. So a move can be tried without spoiling the match, and an invalid move cannot leave it half changed. Of the 91 rule functions, 66 are pure, and the other 25 only take a random number, which is passed in. Outside the rules, `game-session` has 12 functions, and only 5 of them change the session they receive.
- **D69. Positions.** When a game starts, each player gets a random position, and position 1 plays first. The client can choose the positions of its own players instead (see D102). The rules only see positions. `game-session` keeps who has which one.
- **D76. Players who never act.** With time limits, their turns run out and the match goes on. If everyone does it, the match never ends, unless the game has a limit of main turns. This is accepted for now.
- **D82. A main action explains itself.** Its kind says how its move is checked, what its outcome is, which status its player has after it, what the others may see, whether it can end a match, and how to pick a random move. The other modules only ask these questions, so a new main action is a new file in `action` and one more name in the list of a match.
- **D86. One session, one game.** `GameSession` is the only part of the Engine that keeps state, and the only place where the match is replaced. To play another game, the client starts another session. The name says that it is stateful: a session starts, remembers what happened, and ends.
- **D87. Settings like Lego blocks.** The client that starts the game chooses them. `completeGame` gives all the blocks, ready to play, and the client can change any of them. It is the only ready game. For now it is the shortest whole match: 2 items for each player, 2 in the Final Answer Set, no bots, random positions, and no limits. With 4 players, that is 10 items. The total follows the other sizes, so nothing is left over, unless the client gives a total too.
- **D88. A client can add main actions.** It gives its own kind, with a chained action if it needs one, and no file of the Engine changes. An incomplete action is refused before the game starts. Its functions receive every set of items, so it must come from whoever builds the game, not from a player. Its functions must be pure, like the ones of the Engine: they change nothing they receive, and have no random numbers of their own. The Engine cannot check that, but a run with `scale-run` helps to find a mistake. A chained action that requires another one is refused, because it would be ignored.
- **D89. From 2 to 8 players.** A bot counts as a player. Any other number is refused with a reason, in the scale runs too. The number of items has no maximum for now.
- **D96. Every game must be able to end.** It goes on until somebody wins, or until the number of main turns that the client chose. So it needs a limit of main turns, or a main action that can end the match. If not, it is refused. With a limit, a game can end without a winner, as with only guesses. If somebody wins earlier, it ends there.
- **D97. What "client" means.** Whoever uses the Engine, for one or more players. `scale-run` is one more client.

Rules that no longer apply:

- **D20, D45, D46, D49, D51 and D59** were about the flows and the files of the two configs.
- **D22 and D23** said how the opponents and the client of the configs moved. See D57 and D99.
- **D95** was the isolated game. See D98.

Rules carried over, unchanged. They have the wording of the step in which they were written, so "today" and "before" mean that step:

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
- **D13. One source of sets.** `final-answer` and `guess` receive the partition instead of a loose Final Answer Set. The match does not own it.
- **D14. Response to a guess.** With no matching item the responder must skip. With one, they must show it. With several, they show exactly one of their choice. So a skip proves the responder holds none of the guessed items.
- **D15. Guess.** It has the same number of items as the Final Answer Set, distinct and from the Global Item Set. It may hold items of any set, including the guesser's own, so a player can bluff. This now holds for every guess, also the automatic ones used for testing.
- **D16. Choice is an input.** The responder's choice is given to `guessing-response`, which only checks it.
- **D17. Response order.** The player after the guesser responds first, then the next ones, going around once. With 3 players, if player 2 guesses, the order is 3, 1. Before, it was always from position 1 to N.
- **D18. End of a guessing round.** The first shown item ends it; otherwise it ends after the last player who must respond. It has no winner, loser or elimination. `guessing-response` says that a `Show` ends it, and `sub-turn` applies it.
- **D21. Player Sets.** Every player gets the same number of random items, from what the Final Answer Set leaves. All the sets must fit in the Global Item Set; what is left is the Remaining Item Set.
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
- **D44. Picking needs 2 items.** While the Player Sets are distributed, as few as 2 items can be left to pick from. So `randomness` has its own minimum, one item to pick and one to leave, instead of the one of the Global Item Set.
- **D47. The sub turn collects, the main action decides.** `sub-turn` only keeps who submitted which move, and `guess` gives the outcome from them, so the shown item is never kept twice. `action` says who must respond.
- **D50. Two kinds of turn.** The main turns are in `main-turn`, and only a winner ends them. The turns in which the others respond are in `sub-turn`, and they end at the first shown item or after the last player.
- **D52. Picking the main action.** On their turn a player picks one of the main actions of the match, today a guess or a Final Answer, and then the turn passes to the next player, who picks again. Any other pick raises `InvalidMainAction` and changes nothing.
- **D53. The main turn waits.** While the others respond to a guess, no main action is possible. The engine responds at once for eliminated players, so the match only waits for players who are still in it, and for no longer than their time limit if there is one.
- **D54. Only a winner ends a match.** There is no limit of turns. A match where nobody ever gives a Final Answer never ends, with or without time limits (see D76).
- **D55. Who sees a Final Answer.** Everyone sees who gave it, its items and whether it was correct, but never which items were incorrect. The Final Answer Set stays secret, also for eliminated players, until there is a winner. Then everyone sees it.
- **D62. Functional core, imperative shell.** The rules are pure functions over plain records: they receive what they need, return the result, and change nothing they receive. `game-session` is the stateful shell around them (see D86). The [engine purity map](https://claude.ai/artifact/CHFFe3GpRSnx7yfHDdyga9#layers) shows where the state was at the end of delivery 3.
- **D64. Copies.** Changing a copy never changes the original, or the other way around. This prevents accidental changes. Protection against hacking is left out for now.
- **D65. Order.** A list always keeps the order in which it was made, because a random number picks a place in the list, not an item. Otherwise the same random numbers could give a different match. Order still does not matter when items are compared.
- **D66. A blueprint for turns.** Every turn answers the same questions: who must act now, what happens with a move, what happens when the time runs out, and what comes next. A `TurnType` gives the answers as four functions, and whoever runs a match only uses the functions of `turn`. The turn type receives everything it needs to play a move, also when it says what comes next, because in "we go" a move can be waiting.
- **D67. Turn types.** `SequentialMainTurn` is "I go, you go". `SimultaneousMainTurn`, "we go", is only a name for now. A turn type is only about the main turns, and its name says so, because the sub turn is the same in all of them.
- **D68. Who must act is a list.** Even in a sequential turn, where it has one player. A move from anyone else raises `InvalidActor`. The list of a match is empty only when the match is over.
- **D70. Available main actions.** The main turn is always for main actions, and the player picks one of those available to them. Today all the main actions of the match always are. A later condition can disable one, and the main turn stays the same.
- **D71. Time limits.** Optional: one for the main turn and one for each response, with the same value by default. The rules have no clock: `game-session` compares the times and says when one ran out (see D91). The time of the guesser stops while the others respond, and an invalid move does not start the time again.
- **D72. Time runs out in a main turn.** The player only loses that turn, and everyone sees it.
- **D73. Time runs out in a response.** The engine responds for the player with a random allowed response, as for an eliminated player. It never skips for a player who has a guessed item. The others see it like any other response.
- **D74. No passing.** A player leaves the list by acting or because the time ran out, never on purpose. After an invalid move, they can try again until the time runs out.
- **D75. Responses are always sequential.** In every turn type, because not going first is an advantage: if someone before you shows an item, you do not have to show anything. So there is one `sub-turn` file, and no sequential version of it.
- **D77. Priority, for "we go" later.** When all the hidden moves are in, they are resolved one at a time in priority order, so a match still has exactly one winner. A priority condition also decides who responds to a guess first. The conditions are not defined yet. In a sequential turn, the turn order is already the priority. What to do with a move that arrives too late is also left for then, because the same player may already have to act again.
- **D78. The match has its own module.** `match` holds the players, the finished turns and what each player sees. It does not decide what a move does, or who is next.
- **D79. What a main action does, and when.** `main-turn` applies a main action to the match, and that is the same in every turn type. The turn type says who must act, when a move is resolved, and who is next.
- **D80. One sub turn for any chained action.** A chained action says which moves are allowed, checks them, and says which ones end the sub turn early. `sub-turn` does the rest: one player at a time, and the engine acts for eliminated players. It is tested with a made-up action, as `action` is, because today the guessing response is the only real one.
- **D81. The sub turn receives its order.** Today the turn type gives the order after the guesser. In "we go", a priority condition can give another one, with no change in `sub-turn`.
- **D83. A match says which main actions it has.** They are given when the match starts, and come from the game settings. An action that is not in the list raises `InvalidMainAction`: "this main action is not available". Every player sees the list.
- **D84. What a main action can change.** It can have an outcome, ask the others for a chained action, and change the status of its own player. One that changes something else, such as who holds an item, needs a new rule first, because the sets of a match never change today. The same goes for one whose move must stay hidden, because today only an outcome can be.
- **D85. The last player left wins.** This is a rule of `match`, not of `final-answer`, because any main action could eliminate a player.
- **D90. Players are only an ID.** The client gives one for each player, such as a UUID, and the session only checks that they are different. Views show positions, never the ID of another player. The client can ask for the position of an ID.
- **D91. When a time limit is applied.** The session has no timer: the current time is passed in, like the random numbers. Every move and every view first checks whether the time has ended, so asking for a view can change the match. A move that arrives at that moment or later is too late. The next player gets their full time from the call that noticed it, so nobody loses a turn before it could be seen.
- **D92. `InvalidMove`.** It is the generic error about a move, and its contract is to give a reason. Each action keeps its own, more specific error, such as `InvalidGuess`, which follows the contract and can say more. The session only looks for `InvalidMove`, so it understands errors that it does not know. Any other error is a mistake in the code of an action, and it is not hidden.
- **D93. What a move gives back.** A valid move gives the new view of the player who sent it. An invalid one gives the reason, and the match stays as it was.
- **D94. While the others respond.** Everyone sees the main action, its move, who has responded and who must respond now, but not what they responded. Before, a player who had to respond could not see the guess in their view. For a guess nothing new is hidden, but in a vote the last players would know how the others voted.

Deliberately left out: everything only "we go" needs, names and other data of players, players who leave a game, protection against hacking, custom bots, longer chains of actions, a turn type added by a client, unequal Player Sets, scoring, item identity, and presentation.
