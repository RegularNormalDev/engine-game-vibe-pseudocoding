# Vocabulary

The shared words of the engine. Use these names when talking about the game and when writing pseudocode. They match delivery 5, interaction 4.

**How to use it.** Read this before naming anything. Add a new term here before using it in pseudocode. "Do not use" lists words that cause confusion. "In Clue-like games" is for comparison only, never a name to use.

## Items and sets

| Term | Meaning | In pseudocode | Do not use | In Clue-like games |
|---|---|---|---|---|
| Item | One thing that can be held or guessed; a plain number for now. | `Item` | card, element | card |
| Global Item Set | All unique items of the game, at least 3. Always written in full. | `globalItemSet`, `buildGlobalItemSet` | global set, deck | deck |
| Item Subset | A set of items taken from the Global Item Set; never empty, never all of it. | `ItemSubset`, `createSubset` | group, list | |
| Subset kind | What a subset is for. | `FinalAnswerSet`, `PlayerSet` | type, category | |
| Final Answer Set | The items to be guessed. At most one. Secret until there is a winner. | `FinalAnswerSet`, `finalAnswerSet` | correct collection, solution | case file |
| Player Set | The items one player holds. At most one per player, all the same size. | `PlayerSet`, `playerSet` | hand | hand |
| Remaining Item Set | Items left over after a partition; may be empty. | `remainingItemSet`, `computeRemainingItemSet` | leftovers, remaining set | |
| Partition | The Global Item Set split into subsets that share nothing, plus the Remaining Item Set. | `Partition`, `partitionItemSet`, `findSubset`, `validateItems`, `validateOwner`, `validateSubsetsTogether`, `assertGlobalItemSet` | deal | |
| Selection | Distinct items drawn at random. | `pickRandomItems`, `drawOneByOne` | sample | |
| Random choice | Any choice that nobody makes. All of them are made in `randomness`, from the random state. Each one also gives the next random state. | `RandomChoice`, `nextRandomInteger`, `pickOneOf`, `isOneTimeIn` | | |
| Seed | The 256 bits that all the random choices of a game follow from, written as a text of 64 characters, each one from `0` to `9` or from `a` to `f`. The client takes it from a secure random source, gives it when the game starts, and keeps it secret. The same seed and the same calls give the same game. In a test case, "the seed 5" is short for a `5` with 63 zeros before it. | `seed`, `validateSeed`, `isSeedText` | password, key | |
| Random state | What the next random choice comes from: the seed and a counter. The match keeps it as plain data, and no player ever sees it. Two fixed ones are for tests. | `RandomState`, `randomState`, `firstRandomState`, `validateRandomState`, `seedOf`, `AlwaysLowest`, `AlwaysHighest` | random source | |
| Counter | How many hashes a game has already used. It starts at 0, and it is the only part of the random state that changes. | `counter`, `MaxCounter` | index, step | |
| Hash | The 32 bytes that SHA-256, a published standard, gives for the seed and a counter. Nobody can work out the seed from it. | `SHA256`, `bytesToHash`, `randomValueOf` | | |
| Secure generator | How the Engine makes its random numbers: each one comes from a new hash, and every number in the range has exactly the same chance. Nobody can work out the seed or another number from the ones they know, even with a program. It is part of the specification, so it gives the same numbers in every language. | `nextRandomInteger` | | |
| Item distribution | Giving each set its items when a game starts: first the Final Answer Set, then a Player Set for each player. | `distributeItems`, `drawFinalAnswerSet`, `distributePlayerSets` | deal, dealing | dealing |
| Set sizes | How many items and players a game has, from 2 to 8 players. All the sets must fit in the Global Item Set. | `SetSizes`, `globalSize`, `finalAnswerSetSize`, `playerCount`, `playerSetSize`, `validateSetSizes`, `MaxPlayers` | | |

## Actions

| Term | Meaning | In pseudocode | Do not use | In Clue-like games |
|---|---|---|---|---|
| Action | One step a player takes to progress the game. It takes exactly one allowed move. | `Action`, `ActionKind`, `currentAction` | move | |
| Actor | The player who does the action. | `actorPosition`, `currentActor` | | |
| Move | What is submitted for an action: a Final Answer, a guess or a response. | `move`, `moveSubmitter`, `PlayerMove`, `mainMove` | action | |
| Allowed move | A move the rules accept at that moment. It may still be incorrect. A player who must act in a sub turn sees theirs. | `allowedMoves`, `allowedResponses`, `allowedResponsesFor`, `allowedChainedMoves`, `allowedMovesSeenBy` | correct move | |
| Main action | The one action a player picks on their turn. Today, a guess or a Final Answer. Each match says which ones it has, and a client can add its own. | `Main`, `mainActions`, `availableMainActions`, `GuessAction`, `FinalAnswerAction`, `startMainAction`, `ChosenAction`, `acceptMainMove`, `canEndMatch`, `randomMainMove`, `randomGuess`, `randomFinalAnswer`, `validateMainAction` | | |
| Chained action | An action that another action requires. Today only the guessing response. | `Chained`, `GuessingResponseAction`, `requiredActions`, `acceptChainedMove`, `playChainedAction`, `randomChainedMove`, `validateChainedAction` | sub action | |
| Action name | The text that stands for a kind of action, such as `"GuessAction"`. A saved game has it instead of the action, because functions cannot be written down. The main actions of a game all have different ones, and a name never changes. A turn type has a name for the same reason. | `name`, `mainActionWithName`, `turnTypeWithName` | ID, key | |
| Active action, Passive action | The actor has several allowed moves, or exactly one. | `ActiveAction`, `PassiveAction`, `activeOrPassive` | | |
| Invalid | Rejected with a reason, and nothing changes. `InvalidMove` is the generic error about a move. Each of the others is a more specific one that follows its contract. | `Invalid`, `InvalidMove`, `InvalidMainAction`, `InvalidFinalAnswer`, `InvalidGuess`, `InvalidResponse`, `InvalidActor` | wrong, incorrect | |
| Engine | What applies the rules. It also submits the responses of eliminated players, of players whose time ran out, and of players who are away. | `Engine`, `automaticMove`, `playForEliminated` | server | |

## Guess and Final Answer

| Term | Meaning | In pseudocode | Do not use | In Clue-like games |
|---|---|---|---|---|
| Final Answer | The items a player submits to win, once. | `finalAnswer`, `acceptFinalAnswer`, `evaluateFinalAnswer` | guess | accusation |
| Correct, Incorrect | Whether a valid Final Answer equals the Final Answer Set. | `Correct`, `Incorrect` | right, wrong | |
| Guess | The items a player asks the others about, as many as the Final Answer Set has. Nobody wins or loses with it. | `guess`, `acceptGuess` | final answer, question | suggestion |
| Guesser | The player who makes the guess. | `guesserPosition` | | |
| Responder | The player who responds to a guess. | `responderPosition` | guesser | |
| Matching Items | Guessed items that are in the responder's Player Set. | `matchingItems` | hits | |
| Response | Show one matching item, or skip. | `Response`, `Show`, `Skip`, `acceptResponse` | answer, reply | disprove |
| Shown item | The item a responder shows. Only the guesser and that responder know which one it is. | `shownItem`, `shownBy`, `skippedBy`, `isItemShown` | replied item | shown card |
| Guessing Response Round | The sub turn of a guess: the responses to it, until one player shows an item or all have skipped. No winner. | a `SubTurn` where `mainAction` is a guess | guessing turn, match | |
| Outcome | What a main action leads to: won or lost for a Final Answer; who skipped, who showed and which item for a guess. | `outcomeOf`, `outcomeSeenBy`, `Won`, `Lost`, `Undecided`, `outcomeOfFinalAnswer`, `outcomeOfFinalAnswerAction`, `finalAnswerOutcomeSeenBy`, `outcomeForRemainingPlayers`, `GuessOutcome`, `outcomeOfGuess`, `outcomeOfGuessAction` | result, resolve | |

## Match, turns and players

| Term | Meaning | In pseudocode | Do not use | In Clue-like games |
|---|---|---|---|---|
| Match | All the main turns, until there is one winner. | `startMatch`, `isMatchOver` | game, round | |
| Match state | A match at one moment: its players, whose turn it is, the open sub turn, the finished turns and the random state. It never changes: a move gives the next one. | `MatchState`, `match` | game state, snapshot | |
| Player | One of those who play a match. The rules only know them by their position, and not who sits there. | `Player`, `position`, `playerAt`, `currentPlayer` | user | |
| Status | Where a player stands in a match. The outcome of a main action can change the one of the player who did it. | `Active`, `Eliminated`, `Winner`, `matchWithStatus`, `statusAfter`, `statusAfterGuess`, `statusAfterFinalAnswer`, `applyStatus` | alive, out | |
| Turn | A time in which one or more players must act. It is over when nobody has to act any more. | `positionsToAct`, `submitMove` | | |
| Turn type | How the main turns work: how many players must act at the same time, when their moves are resolved, and who is next. It says nothing about sub turns. | `TurnType`, `playMove`, `playLostTurn`, `nextTurn`, `continueMatch` | mode | |
| Sequential main turn | "I go, you go": one player must act, their move is resolved at once, and then the next player must act. | `SequentialMainTurn`, `positionsToActInSequentialMainTurn`, `playMoveInSequentialMainTurn`, `playLostTurnInSequentialMainTurn`, `nextTurnInSequentialMainTurn` | | |
| Turn order | Positions 1 to N, and then 1 again. Each player gets a random position when a match starts, unless the client chose the positions. Main turns skip eliminated players. | `drawPositions`, `randomOrderOf`, `currentPosition`, `advanceTurn`, `positionsAfter` | cycle | |
| Main turn | The turn on which a player picks one main action. | `playMainAction`, `continueMainTurn`, `finishMainTurn` | round | |
| Sub turn | The turns in which the other players do a chained action. The main turn waits. It is always sequential, in every turn type. Today it is always a Guessing Response Round. | `SubTurn`, `subTurn`, `startSubTurn`, `playSubTurnMove`, `endsSubTurn`, `isSubTurnOver`, `SubTurnView`, `visibleSubTurn` | | |
| Time limit | How long a player may take to act. Optional: one for the main turn and one for each response. | `TimeLimits`, `createTimeLimits`, `currentTimeLimit`, `runOutOfTime`, `OutOfTime` | timeout | |
| Lost turn | A main turn that passes without an action, because the time of its player ran out, or because they were away. Its outcome says which one: `OutOfTime` or `Away`. A player never loses a turn on purpose. | `loseMainTurn`, `playLostTurn`, `playForAway`, `playWithoutPlayer` | skipped turn | |
| Played turn | A finished main turn, with its move and its outcome. A lost turn has no move. | `PlayedTurn`, `playedTurns`, `matchWithPlayedTurn` | history | |
| Player view | What one player may know of the match. | `PlayerView`, `matchSeenBy`, `playedTurnSeenBy`, `guessOutcomeSeenBy`, `viewerPosition` | | |
| Hidden | What a player sees instead of something they may not know: the shown item, the Final Answer Set, or the sets of a game. | `Hidden` | | |

## Game session

| Term | Meaning | In pseudocode | Do not use | In Clue-like games |
|---|---|---|---|---|
| Client | Whoever uses the Engine, for one or more players: an app, or a test. | the caller of `game-session` | user | |
| Game | What a client sets up and plays in one session: a whole match, or something shorter, such as one guess. | `GameSettings` | match | |
| Game session | One game, from its start to its end. A saved game that comes back gets a new one. It is the only part of the Engine that keeps state. | `GameSession`, `startGameSession`, `sendMove`, `viewFor`, `replaceMatch`, `positionsToActIn`, `isGameOver` | wrapper | |
| Pause | Stopping the time of a game. Nobody can act, no time limit ends and no bot plays, until the client resumes the game. The client asks for it, or it happens by itself when everyone is away. It is not part of the match. | `pause`, `resume`, `isPaused`, `stopTime`, `isEveryoneAway` | stop, freeze | |
| Remaining time | How much time whoever must act now still has. A pause keeps it, and so does a saved game. After that, the time goes on from there, and never from the full time limit. | `remainingTime`, `remainingTimeAt`, `validateRemainingTime` | time left, rest | |
| Tick | A call that only applies the time limits, for no player. It says whether the session changed. | `tick` | update, refresh | |
| Saved game | A game that is written down, so that it can go on later, or in another place. The Engine gives and reads its data, and the client writes it down and keeps it. | `exportSession`, `restoreSession` | backup | |
| Snapshot | The data of a saved game: the whole game session at one moment, with names instead of functions. It is as secret as the session. | `Snapshot`, `SnapshotVersion`, `snapshotOf`, `validateSnapshot`, `settingsWithNames`, `settingsWithKinds`, `matchWithNames`, `matchWithKinds` | save, state | |
| Replay log | Everything that is needed to play a game again from the start: its seed, its settings, when it started, and its events. The session writes it. It is as secret as the seed, so the players only get it when the game is over. | `ReplayLog`, `log`, `LogVersion`, `newLog`, `exportLog`, `logUpTo`, `validateLog`, `validateLogFor`, `mainActionNamesInLog` | history, journal | |
| Event | One thing that happened in a game and that a replay cannot work out on its own: a call of the client that was accepted, a time limit that ended, or a saved game that came back. | `ReplayEvent`, `events`, `eventCount`, `moveEvent`, `logWithEvent`, `addEvent`, `MoveSent`, `Paused`, `Resumed`, `MarkedAway`, `MarkedPresent`, `ReplacedWithBot`, `SeatReclaimed`, `TimeExpired`, `Restored` | action, step | |
| Replay | Playing a game again from its replay log, up to any event. It gives a session like the one of that moment. | `replay`, `sessionAfterEvent`, `playEvent`, `moveOfEvent` | rerun, playback | |
| Player number | What a replay log has instead of a player ID: 1 for the first ID that the client gave, 2 for the second one, and so on. It is not the position. | `playerNumberOf`, `settingsWithNumbers` | position, ID | |
| Registry | The main actions and the turn types that a saved game or a replay log can have. With it, each name in them becomes the real action or turn type again. | `Registry`, `engineRegistry`, `validateRegistry`, `validateNames` | catalog, list of plugins | |
| Game settings | What the client chooses before a game starts, block by block. | `GameSettings`, `validateGameSettings`, `validatePlayers`, `validatePositions`, `validateMainActions`, `validateTurns`, `setSizesOf` | parameters, config | |
| Complete game | The settings of a whole match, ready to play. The client can change any block. | `completeGame` | default game | |
| Bot | A player that the Engine plays, at random. A game can start with some or with none, but never with only bots. A bot can also take the place of a player later. | `botCount`, `botMove`, `playForBot`, `botMainAction`, `BotTurnsPerEndingAction` | opponent | |
| Ending action | A main action that can end the match, because its player can win or be eliminated. Today, only the Final Answer. | `canEndMatch`, `BotTurnsPerEndingAction` | | |
| Limit of main turns | How many main turns a game has at most. Without it, the game goes on until somebody wins. | `mainTurnLimit` | rounds | |
| Chosen positions | The positions that the client gives to its players, instead of random ones. | `chosenPositions` | role | |
| Tutorial | A short game to learn or to test an action, such as one guess. It is only an example of settings, not another type of game. | `mainTurnLimit`, `showSetsAtEnd` | demo, isolated game | |
| Player ID | What identifies a player outside the rules, such as a UUID. The rules only see positions. | `playerId`, `playerIds` | name | |
| Seat | One position of a game: which player ID it belongs to, and its state. A bot of the settings has a seat with no player ID. | `Seat`, `seats`, `drawSeats`, `seatOfPlayer`, `positionOfPlayer` | | |
| Seat state | Who plays a seat now: its player (`Present`), nobody (`Away`) or a bot (`Bot`). The client changes it, and everyone sees it. The rules of the match do not know it. | `state`, `SeatView`, `seatStates`, `visibleSeatStates`, `changeSeat`, `seatStateReason` | connection, online | |
| Present | The player of this seat plays it. Every player starts like this. | `Present`, `markPresent` | active, connected | |
| Away | The client says that the player of this seat does not play now, for any reason: a lost connection, or no answer for a long time. Their main turns are lost at once, and the Engine responds for them. They keep their seat and can come back. | `Away`, `markAway` | left, offline, disconnected | |
| Bot takeover | A bot plays the seat of a player until they take it back. The seat still belongs to that player. | `replaceWithBot`, `reclaimSeat` | substitute | |
| Automatic play | What the Engine plays with nobody sending a move: the lost turns and the responses of away players, and the moves of the bots. It goes on until a present player must act, the game pauses, or it is over. | `playAutomatically` | auto-play | |
| Kick | What a client does when a player must not play any more: it marks them as away or replaces them with a bot, and does not let them back. The Engine has no call for it, and nobody is eliminated by it. | `markAway`, `replaceWithBot` | ban, remove | |
| Session view | What one player may know of the game: their player view, who must act now and until when, whether the game is paused, and the state of each seat. | `SessionView`, `sessionSeenBy` | | |
| Current time | The time of a call, given by the client. The Engine has no clock. | `now`, `actingSince`, `timeEndsAt`, `applyTime`, `timeLimitNow` | timer | |

## Scale runs, only for testing

These words belong to `scale-run`, which plays the same game with many sizes. The Engine does not need them.

| Term | Meaning | In pseudocode | Do not use | In Clue-like games |
|---|---|---|---|---|
| Scale run | The same game, played once for each combination of sizes. | `runScale`, `SizesToTry` | batch, config | |
| Game report | How one game of a scale run went, with every set and every full outcome. | `GameReport`, `runGame`, `invalidReport`, `Completed` | result | |
| Client's move | What the test sends for a player of the client. The test can look at the sets, which a real player never sees. | `clientMoveFor` | | |

## Words that are easy to confuse

| These | Difference |
|---|---|
| Final Answer and Final Answer Set | What a player submits, and what is true. |
| Final Answer and Guess | One wins or eliminates, and each player has only one. The other only asks, and can be repeated. |
| Guess and Guessing Response | Asking about items, and responding to it. |
| Action and Move | What a player does, and what they submit for it. |
| Incorrect and Invalid | An incorrect Final Answer loses. An invalid move is rejected, and the player chooses again. |
| Outcome and Response | What a main action leads to, and what a responder does. |
| Outcome and Result | What a main action leads to, and what a test case expects. |
| Active player and Active action | Still in the match, and having a choice. |
| Main turn and Sub turn | The turn of the player who picks an action, and the turns of the players who respond to it. |
| Turn type and Main turn | How the main turns of a whole match work, and one of those turns. |
| Main action and Main turn | What the player does, and when they do it. A main action does the same to the match in every turn type. |
| Available main action and Allowed move | What a player can pick on their turn, and what they can submit for it. |
| Seed and Random state | What the client gives when a game starts, and what the match keeps now: that same seed, and a counter that goes up. So both are secret. |
| Match and Match state | All of it, from the start to the winner, and how it is at one moment. |
| Match state and Game session | What the rules receive and return, and what keeps the latest one, together with the sets, the seats and the settings. |
| Game session and Snapshot | A game that is being played, and the data of it at one moment. The game goes on after a snapshot is made, and the snapshot stays the same. |
| Snapshot and Replay log | How a game is at one moment, so that it can go on, and all that happened from the start, so that it can be played again. |
| Restoring and Replaying | A saved game goes on from where it was, and a replayed game is played again from the start. |
| Event and Played turn | What came from outside the Engine, such as a call, and a finished main turn, which can come from several events or from none. |
| Player number and Position | The place of a player in the list that the client gave, and their place in the turn order. |
| Match state and Snapshot | What the rules work with, and a whole game session that can be written down. The second one has the first one in it. |
| Match and Guessing Response Round | Has a winner, and has none. |
| Game and Match | What a client sets up and plays in a session, and all the main turns until there is one winner. A game can end before that, when it has a limit of main turns. |
| Complete game and Tutorial | The only settings that the Engine gives ready to play, and an example of what a client builds from them. |
| Player and Player ID | Who the rules know by a position, and who that is outside the rules. |
| Client and Player | Whoever uses the Engine, and one of those who play a match. One client can play for several players. |
| Player view and Session view | What a player may know of the match, and the same with who must act and until when. |
| Invalid move and other errors | A move that the rules reject, so nothing changes, and a mistake in the code of an action, which is never hidden. |
| Player and Player Set | One of those who play, and the items they hold. |
| Remaining Item Set and remaining players | Items left after a partition, and players still Active. |
| Engine and Bot | What applies the rules, and a player of the match who is not of the client. For a player who is eliminated or away, or whose time ran out, the Engine responds, but they do not become a bot. |
| Time limit and Remaining time | How long a player may take to act, and how much of that is still left. |
| Present and Active | The player of a seat plays it now, and a player is still in the match. A player can be Active and away. |
| Away and Eliminated | A player who is not playing now, but can come back and even win, and one who is out of the match until its end. |
| Away as a seat state and as an outcome | How a seat is now, and why one main turn was lost. The finished turn still says `Away` after the player comes back. |
| Away and OutOfTime | The client said that the player is not there, so the turn passes at once, and the player had time to act but did not. |
| Away and Bot | Nobody plays the seat, and a bot plays it. An away player loses their main turns, and a bot has real ones. |
| markPresent and reclaimSeat | An away player comes back, and a player takes their seat back from a bot. |
| Paused and Over | The game goes on when the client resumes it, and it never goes on. A game is never both. |
| Main actions of the settings and Registry | The ones that this game has, and all the ones that a saved game can have. |
| Player ID and Action name | Who a player is, and which kind of action it is. |
| Time limit and Limit of main turns | How long a player may take to act, and how many main turns the game has. |

## Naming rules

1. A function that does, builds or checks something starts with a verb: `playMainAction`, `distributeItems`, `validateSetSizes`.
2. A function that only tells something is named for what it returns: `matchingItems`, `outcomeOfFinalAnswer`. A yes or no question starts with `is`: `isMatchOver`.
3. A function of one action carries that action's name: `outcomeOfGuess`.
4. What several actions use has a neutral name: `startMatch`.
5. One term per concept, and one concept per term.
6. Records, kinds, statuses and errors are written `LikeThis`; functions and values `likeThis`; modules and files `like-this`.
7. An error carries the name of what it rejects: `InvalidGuess`, `InvalidResponse`. If it is about a move, it is an `InvalidMove`.

## Not built yet

| Term | Meaning |
|---|---|
| Item identity | What an item is, beyond its number. |
| Simultaneous main turn | "We go", `SimultaneousMainTurn`: several players must act at the same time. Their moves stay hidden until all are in. |
| Priority | In a simultaneous main turn, the condition that decides whose move is resolved first, and who responds to a guess first. |
| Custom bot | A bot that plays in its own way, for example a smarter one (an AI bot). |
