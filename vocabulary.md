# Vocabulary

The shared words of the engine. Use these names when talking about the game and when writing pseudocode. They match delivery 4, interaction 3.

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
| Selection | Distinct items drawn at random. | `pickRandomItems`, `drawOneByOne`, `randomInteger` | sample | |
| Item distribution | Giving each set its items when a game starts: first the Final Answer Set, then a Player Set for each player. | `distributeItems`, `drawFinalAnswerSet`, `distributePlayerSets` | deal, dealing | dealing |
| Set sizes | How many items and players a game has, from 2 to 8 players. All the sets must fit in the Global Item Set. | `SetSizes`, `globalSize`, `finalAnswerSetSize`, `playerCount`, `playerSetSize`, `validateSetSizes`, `validateCommonSizes`, `MaxPlayers` | | |

## Actions

| Term | Meaning | In pseudocode | Do not use | In Clue-like games |
|---|---|---|---|---|
| Action | One step a player takes to progress the game. It takes exactly one allowed move. | `Action`, `ActionKind`, `currentAction` | move | |
| Actor | The player who does the action. | `actorPosition`, `currentActor` | | |
| Move | What is submitted for an action: a Final Answer, a guess or a response. | `move`, `moveSubmitter`, `PlayerMove`, `mainMove` | action | |
| Allowed move | A move the rules accept at that moment. It may still be incorrect. | `allowedMoves`, `allowedResponses`, `allowedResponsesFor` | correct move | |
| Main action | The one action a player picks on their turn. Today, a guess or a Final Answer. Each match says which ones it has, and a client can add its own. | `Main`, `mainActions`, `availableMainActions`, `GuessAction`, `FinalAnswerAction`, `startMainAction`, `ChosenAction`, `acceptMainMove`, `canEndMatch`, `randomMainMove`, `randomGuess`, `randomFinalAnswer`, `validateMainAction` | | |
| Chained action | An action that another action requires. Today only the guessing response. | `Chained`, `GuessingResponseAction`, `requiredActions`, `acceptChainedMove`, `playChainedAction`, `randomChainedMove`, `validateChainedAction` | sub action | |
| Active action, Passive action | The actor has several allowed moves, or exactly one. | `ActiveAction`, `PassiveAction`, `activeOrPassive` | | |
| Invalid | Rejected with a reason, and nothing changes. `InvalidMove` is the generic error about a move. Each of the others is a more specific one that follows its contract. | `Invalid`, `InvalidMove`, `InvalidMainAction`, `InvalidFinalAnswer`, `InvalidGuess`, `InvalidResponse`, `InvalidActor` | wrong, incorrect | |
| Engine | What applies the rules. It also submits the responses of eliminated players, and of players whose time ran out. In an isolated game, it plays every position except the one of the client. | `Engine`, `automaticMove`, `playForEliminated`, `playForEngine`, `enginePlayers`, `randomMove` | bot, server | |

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
| Match | All the main turns, until there is one winner. | `Match`, `startMatch`, `isMatchOver` | game, round | |
| Player | A seat in a match, identified by its position. | `Player`, `position`, `playerAt`, `currentPlayer` | user | |
| Status | Where a player stands in a match. The outcome of a main action can change the one of the player who did it. | `Active`, `Eliminated`, `Winner`, `matchWithStatus`, `statusAfter`, `statusAfterGuess`, `statusAfterFinalAnswer`, `applyStatus` | alive, out | |
| Turn | A time in which one or more players must act. It is over when nobody has to act any more. | `positionsToAct`, `submitMove` | | |
| Turn type | How the main turns work: how many players must act at the same time, when their moves are resolved, and who is next. It says nothing about sub turns. | `TurnType`, `playMove`, `playOutOfTime`, `nextTurn`, `continueMatch` | mode | |
| Sequential main turn | "I go, you go": one player must act, their move is resolved at once, and then the next player must act. | `SequentialMainTurn`, `positionsToActInSequentialMainTurn`, `playMoveInSequentialMainTurn`, `playOutOfTimeInSequentialMainTurn`, `nextTurnInSequentialMainTurn` | | |
| Turn order | Positions 1 to N, and then 1 again. Each player gets a random position when a match starts. Main turns skip eliminated players. | `drawPositions`, `randomOrderOf`, `currentPosition`, `advanceTurn`, `positionsAfter` | cycle | |
| Main turn | The turn on which a player picks one main action. | `playMainAction`, `continueMainTurn`, `finishMainTurn`, `loseMainTurn` | round | |
| Sub turn | The turns in which the other players do a chained action. The main turn waits. It is always sequential, in every turn type. Today it is always a Guessing Response Round. | `SubTurn`, `subTurn`, `startSubTurn`, `playSubTurnMove`, `endsSubTurn`, `isSubTurnOver`, `SubTurnView`, `visibleSubTurn` | | |
| Time limit | How long a player may take to act. Optional: one for the main turn and one for each response. | `TimeLimits`, `createTimeLimits`, `currentTimeLimit`, `runOutOfTime`, `OutOfTime` | timeout | |
| Played turn | A finished main turn, with its move and its outcome. If the time ran out, it has no move. | `PlayedTurn`, `playedTurns`, `matchWithPlayedTurn` | history | |
| Player view | What one player may know of the match. | `PlayerView`, `matchSeenBy`, `playedTurnSeenBy`, `guessOutcomeSeenBy`, `viewerPosition` | | |
| Hidden | What a player sees instead of something they may not know: the shown item, the Final Answer Set, or the sets of a game. | `Hidden` | | |

## Game session

| Term | Meaning | In pseudocode | Do not use | In Clue-like games |
|---|---|---|---|---|
| Client | Whoever uses the Engine, for one or more players: an app, or a test config. | the caller of `game-session` | user | |
| Game | What a client sets up and plays in one session: a whole match, or an isolated game. | `GameSettings` | match | |
| Game session | One game, from its start to its end. It is the only part of the Engine that keeps state. | `GameSession`, `startGameSession`, `sendMove`, `viewFor`, `replaceMatch`, `positionsToActIn`, `isGameOver` | wrapper | |
| Game settings | What the client chooses before a game starts, block by block: the player IDs, the sizes, the main actions, the turn type and the time limits. | `GameSettings`, `validateGameSettings`, `validateBlocks`, `validateWholeMatch`, `validateIsolatedGame`, `setSizesOf` | parameters | |
| Complete game | The settings of a whole match, ready to play. The client can change any block. | `completeGame` | default game | |
| Isolated game | One main action on its own, with its chained action if it has one. It ends after one main turn. | `isolatedGame`, `isolatedRole` | demo | |
| Role | In an isolated game, what the client does: the main action, or the chained action that it requires. | `isolatedRole`: `Main` or `Chained` | | |
| Player ID | What identifies a player outside the rules, such as a UUID. The rules only see positions. | `playerId`, `playerIds` | name | |
| Seat | A player ID and its position in one game. | `Seat`, `seats`, `drawSeats`, `positionOfPlayer` | | |
| Session view | What one player may know of the game: their player view, who must act now and until when. | `SessionView`, `sessionSeenBy` | | |
| Current time | The time of a call, given by the client. The Engine has no clock. | `now`, `actingSince`, `timeEndsAt`, `applyTime` | timer | |

## Scenarios, only for testing

These words belong to `config`, which prepares and runs the tests. The engine does not need them.

| Term | Meaning | In pseudocode | Do not use | In Clue-like games |
|---|---|---|---|---|
| Isolated config, Connected config | Tests one flow on its own, or plays a whole match. | `isolated-config`, `connected-config` | | |
| Flow | The one action a scenario of the isolated config tests. | `flow`: `FinalAnswer`, `GuessingResponse`, `Guess` | mode | |
| Scenario | One run with given settings: one flow, or one whole match. | `runScenario`, `runFinalAnswerScenario`, `runGuessingResponseScenario`, `runGuessScenario`, `runMatchScenario`, `ScenarioResult`, `MatchScenarioResult`, `Completed`, `seenBy` | test, game | |
| Scenario settings | What a test chooses for a scenario. | `FinalAnswerConfig`, `GuessingResponseConfig`, `GuessConfig`, `MatchConfig`, `validateFinalAnswerConfig`, `invalidResult`, `invalidMatch` | parameters | |
| Scale run | Many scenarios, one per combination of settings. | `runFinalAnswerScale`, `runGuessingResponseScale`, `runGuessScale`, `runMatchScale`, `runEveryCombination` | batch | |
| Client's player | The one player for whom the test chooses the moves: position 1, or position 2 in the guessing response flow. The configs call this player "the client". | `clientAnswerFor`, `clientGuessFor`, `clientResponseFor`, `clientActionFor`, `mainActionInMatch`, `responseInMatch`, `nextResponse`, `playGuess`, `playNextFinalAnswer`, `playNextMove` | user | |
| Opponent | Any other player. They act at random. | `randomOpponentAction`, `OpponentTurnsPerFinalAnswer` | bot | |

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
| Match and Guessing Response Round | Has a winner, and has none. |
| Game and Match | What a client sets up and plays in a session, and all the main turns until there is one winner. A whole match is a game, but an isolated game is not a whole match. |
| Complete game and Isolated game | A whole match, until there is one winner, and one action on its own, for one main turn. |
| Player and Player ID | The seat, which the rules know by its position, and who sits there. |
| Client and Player | Whoever uses the Engine, and a seat in a match. One client can play for several players. |
| Player view and Session view | What a player may know of the match, and the same with who must act and until when. |
| Invalid move and other errors | A move that the rules reject, so nothing changes, and a mistake in the code of an action, which is never hidden. |
| Player and Player Set | The seat, and the items held in it. |
| Remaining Item Set and remaining players | Items left after a partition, and players still Active. |
| Engine and Opponent | The Engine responds for eliminated players, and for players whose time ran out, in every match. It also plays the other positions of an isolated game. Opponents exist only for testing. |

## Naming rules

1. A function that does, builds or checks something starts with a verb: `playMainAction`, `distributeItems`, `validateSetSizes`.
2. A function that only tells something is named for what it returns: `matchingItems`, `outcomeOfFinalAnswer`. A yes or no question starts with `is`: `isMatchOver`.
3. A function of one flow carries that flow's name: `outcomeOfGuess`.
4. What several flows use has a neutral name: `startMatch`.
5. One term per concept, and one concept per term.
6. Records, kinds, statuses and errors are written `LikeThis`; functions and values `likeThis`; modules and files `like-this`.
7. An error carries the name of what it rejects: `InvalidGuess`, `InvalidResponse`. If it is about a move, it is an `InvalidMove`.

## Not built yet

| Term | Meaning |
|---|---|
| Item identity | What an item is, beyond its number. |
| Simultaneous main turn | "We go", `SimultaneousMainTurn`: several players must act at the same time. Their moves stay hidden until all are in. |
| Priority | In a simultaneous main turn, the condition that decides whose move is resolved first, and who responds to a guess first. |
| Player who left | A player who is no longer in the match, without being eliminated. |
| AI bot | A smarter opponent, for offline games. |

## Names left as they are

Two names in `isolated-config` do not fully follow the rules above. They stay, because that file is only for testing.

| Name | Point |
|---|---|
| `FinalAnswer`, `Guess` | Each is both a move and a flow. |
| Reason "subset must be smaller than the global item set" | It is about the Final Answer Set, but does not name it. |
