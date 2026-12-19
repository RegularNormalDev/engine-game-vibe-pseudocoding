# Vocabulary

The shared words of the engine. Use these names when talking about the game and when writing pseudocode. They match delivery 2, interaction 5.

**How to use it.** Read this before naming anything. Add a new term here before using it in pseudocode. "Do not use" lists words that cause confusion. "In Clue-like games" is for comparison only, never a name to use.

## Items and sets

| Term | Meaning | In pseudocode | Do not use | In Clue-like games |
|---|---|---|---|---|
| Item | One thing that can be held or guessed; a plain number for now. | `Item` | card, element | card |
| Global Item Set | All unique items of the game, at least 2. | `globalItemSet`, `globalSize` | deck, global set | deck |
| Item Subset | A set of items taken from the Global Item Set; never empty, never all of it. | `ItemSubset`, `createSubset` | group, list | |
| Subset kind | What a subset is for. | `FinalAnswerSet`, `PlayerSet` | type, category | |
| Final Answer Set | The items to be guessed. At most one. | `FinalAnswerSet`, `finalAnswerSet` | correct collection, solution | case file |
| Player Set | The items one player holds. At most one per player, all the same size. | `PlayerSet`, `playerSetSize`, `dealPlayerSets` | hand | hand |
| Remaining Item Set | Items left over after a partition; may be empty. | `remainingItemSet`, `computeRemainingItemSet` | leftovers, remaining | |
| Partition | The Global Item Set split into subsets that share nothing, plus the Remaining Item Set. | `Partition`, `partitionItemSet`, `findSubset`, `validateItems`, `validateOwner`, `validateSubsetsTogether`, `assertGlobalItemSet` | deal | |
| Selection | Distinct items drawn at random. | `pickRandomItems`, `randomInteger` | sample | |

## Final answer flow

| Term | Meaning | In pseudocode | Do not use | In Clue-like games |
|---|---|---|---|---|
| Final Answer | The items a player submits, once. | `finalAnswer`, `evaluateFinalAnswer` | guess | accusation |
| Correct, Incorrect | Whether a valid Final Answer equals the Final Answer Set. | `Correct`, `Incorrect` | right, wrong set | |
| Outcome | What an answer means for the player. | `Won`, `Lost`, `Undecided`, `outcomeOfFinalAnswer`, `outcomeForRemainingPlayers` | result, resolve | |
| Invalid Final Answer | An answer that is not judged: empty, duplicated, unknown item or wrong size. | `InvalidFinalAnswer` | wrong answer | |
| Final Answer Match | The turns in which players submit Final Answers until there is one winner. | `startFinalAnswerMatch`, `playFinalAnswerTurn`, `isFinalAnswerMatchOver` | game, round | |

## Guessing response flow

| Term | Meaning | In pseudocode | Do not use | In Clue-like games |
|---|---|---|---|---|
| Guess | Items asked about. In delivery 2 it is generated, not made by a player. | `guess`, `guessSize`, `InvalidGuess` | final answer, question | suggestion |
| Responder | The player answering a guess. | `responderPosition` | guesser | |
| Matching Items | Guessed items that are in the responder's Player Set. | `matchingItems` | hits | |
| Response | Show one item, or skip. | `Response`, `Show`, `Skip`, `allowedResponses`, `acceptResponse`, `InvalidResponse` | answer, reply | disprove |
| Guessing Response Round | Players respond in turn until one shows or all have skipped. No winner. | `GuessingResponseRound`, `startGuessingResponseRound`, `playGuessingResponseTurn`, `isGuessingResponseRoundOver`, `shownBy`, `shownItem` | guessing turn, match | |

## Turns and players

| Term | Meaning | In pseudocode | Do not use | In Clue-like games |
|---|---|---|---|---|
| Player | A seat in the turn order. | `Player`, `position` | user | |
| Status | Where a player stands in a Final Answer Match. | `Active`, `Eliminated`, `Winner` | alive, out | |
| Turn Order | Positions 1 to N with no wrap-around; used by both flows. | `TurnOrder`, `startTurnOrder`, `currentPlayer`, `advanceTurn` | match, cycle | |

## Scenarios

| Term | Meaning | In pseudocode | Do not use | In Clue-like games |
|---|---|---|---|---|
| Flow | The one module a scenario tests. | `flow`: `FinalAnswer`, `GuessingResponse` | mode | |
| Scenario | One run of one flow with given settings. | `runScenario`, `runFinalAnswerScenario`, `runGuessingResponseScenario`, `ScenarioResult`, `Completed`, `Invalid` | test, game | |
| Settings | What a client chooses for a scenario. | `FinalAnswerConfig`, `GuessingResponseConfig`, `finalAnswerSetSize`, `playerCount` | parameters | |
| Setup and checks | Building the Global Item Set and rejecting bad settings before a scenario runs. | `buildGlobalItemSet`, `validateCommonSettings`, `validateFinalAnswerConfig`, `validateGuessingResponseConfig`, `invalidResult` | sanitize | |
| Scale run | Many scenarios, one per combination of settings. | `runFinalAnswerScale`, `runGuessingResponseScale` | batch | |
| Client, Opponent | The client is position 1 and chooses its own moves; opponents act at random. | `clientAnswerFor`, `clientResponseFor`, `randomOpponentResponse` | user, bot | |

## Words that are easy to confuse

| These | Difference |
|---|---|
| Final Answer and Final Answer Set | What a player submits, and what is true. |
| Guess and Guessing Response | Asking about items (not built yet), and answering it. |
| Player and Player Set | The seat, and the items held in it. |
| Remaining Item Set and remaining players | Items left after a partition, and players still Active. |
| Final Answer Match and Guessing Response Round | Has a winner, and has none. |
| Outcome and Response | What a Final Answer does, and what a responder does. |

## Naming rules

1. A function that does something starts with a verb: `playFinalAnswerTurn`, `dealPlayerSets`.
2. A function that only answers a question is named for what it returns: `matchingItems`, `outcomeOfFinalAnswer`. A yes or no question starts with `is`.
3. A function of one flow carries that flow's name: `isFinalAnswerMatchOver`.
4. What both flows use has a neutral name: `startTurnOrder`.
5. One term per concept, and one concept per term.
6. Records, kinds, statuses and errors are written `LikeThis`; functions and values `likeThis`.

## Not built yet

| Term | Meaning |
|---|---|
| Guess action | A player choosing a guess. Planned for a later delivery. |
| Cyclic turn | A turn order that returns to position 1. |
| Item identity | What an item is, beyond its number. |

## Open naming points

Places where interaction 5 does not fully follow the rules above. None is changed yet.

| Name | Point |
|---|---|
| `FinalAnswer` | Used both for the submitted items and as the flow value in `config`. |
| `evaluateFinalAnswer` | Only returns a value but is named as an action (rule 2). |
| `InvalidResponse` | Does not say it belongs to the guessing response flow, unlike `InvalidFinalAnswer`. |
| `Remaining` | The rejected subset kind is shorter than the term Remaining Item Set. |
| Reason "subset must be smaller than the global set" | `config` uses it for the Final Answer Set size, while its empty case says "final answer set". |
