# Connected Config: pseudocode

## 1. Responsibility

Let a client play a whole match against opponents, with a guess or a Final Answer on each turn, until there is one winner, and report what happened.

### Engine rules, and what is only for testing

**Everything in this file is only for testing.** But some parts do a job that a real match needs too. The Engine now has its own version of them in `game-session` and `game-settings`, and the next interaction makes this config use them:

| Only for testing | Where | What the engine needs |
|---|---|---|
| Starting a match: check the sizes, distribute the items, choose the main actions, start the turns | `runMatchScenario`, `MatchConfig` | The same steps with the real game settings, and a place to keep the match and its sets |
| Asking for the next move | `playNextMove`, `mainActionInMatch`, `responseInMatch` | To know who must act, and to wait for their move |
| The two functions of the client | `clientActionFor`, `clientResponseFor` | The moves of real players |
| An invalid move ends the scenario | `runMatchScenario`, `invalidMatch` | Nothing changes, and the same player chooses again. `turn` already allows this |
| Random opponents | `randomOpponentAction`, `OpponentTurnsPerFinalAnswer` | Nothing. An AI bot for offline games is a later topic |
| The report, with every set and every full outcome | `MatchScenarioResult` | Nothing. A player only gets what `matchSeenBy` gives them |
| Playing many matches at once | `runMatchScale` | Nothing |

## 2. Domain rules

### The scenario

- One scenario is one whole match, so it ends only when there is a winner.
- This config holds no game rules. `item-distribution` gives each set its items, and `turn` runs the match, with `SequentialMainTurn`.
- An invalid config returns `Invalid` with a reason. It is never silently fixed.
- Passing a fixed `randomInteger` makes a scenario reproducible.
- The report has the winner, the sets, every finished turn with its outcome, and what each player sees of the match when it is over.

| Setting | Meaning |
|---|---|
| `globalSize`, `finalAnswerSetSize`, `playerCount`, `playerSetSize` | the sizes of `item-distribution`, with the same limits |
| `clientActionFor` | receives what the client knows, returns their `ChosenAction` for this turn: a `GuessAction` or a `FinalAnswerAction`, with its items |
| `clientResponseFor` | receives what the client knows and the guess, returns their `Response` |

### The client

- The client is position 1, so they play first. Positions 2 to N are opponents.
- They pick a main action on each of their turns. They also respond when an opponent guesses, if nobody has shown an item before them.
- They only get what a player may know, the `PlayerView` of `match`. A test with a fixed `randomInteger` still knows every set, so it can win on purpose.
- Their choice may raise `InvalidMainAction`, `InvalidGuess`, `InvalidFinalAnswer` or `InvalidResponse`. The scenario then returns `Invalid` with that reason.
- After an incorrect Final Answer they are never asked again. The engine responds for them, and the match goes on until there is a winner.

### The opponents

- They act at random, like the most basic human opponent, and remember nothing.
- On each turn, an opponent gives a Final Answer 1 time in 5 on average, and guesses the other times. So every match ends sooner or later, even if the client only guesses.
- The items are random items of the whole Global Item Set, both for a guess and for a Final Answer.
- An opponent who has to respond gives a random allowed response.
- A smarter opponent, such as an AI bot for offline games, is left for later.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into kinds, tested differently:

- **Results (M, K, O):** the match is `Completed` and the report says how it went, or the client or an opponent gets what they should.
- **Invalid input (MI):** the scenario returns `Invalid` with a reason, for invalid sizes or an invalid choice of the client. No match is reported.
- **Precondition failures:** none. Invalid sizes are rejected before the items are distributed.
- **Scale runs (R):** many scenarios at once.

`When` is always `runMatchScenario(config, randomInteger)`, unless stated otherwise.

The sizes are `globalSize 10`, `finalAnswerSetSize 2`, `playerCount 3` and `playerSetSize 2`, unless stated otherwise. A fixed `randomInteger` makes the opponents do what each case says, and distributes the items in order:

- Final Answer Set `[1, 2]`
- Player Sets `[3, 4]` (position 1, the client), `[5, 6]` (position 2) and `[7, 8]` (position 3)
- Remaining Item Set `[9, 10]`

When a case does not say what is guessed, the guess is `[9, 10]`, so everyone skips. When it does not say how the client responds, they show the first guessed item in their Player Set, or skip if they hold none.

### 3.1 A whole match

| # | Given | Then |
|---|---|---|
| M1 | the client gives the Final Answer `[1, 2]` on their first turn | The client is the `Winner` after 1 turn. No opponent plays |
| M2 | the client guesses `[5, 7]`, the opponents guess, and the client gives the Final Answer `[1, 2]` | The client is the `Winner` after 4 turns, by positions 1, 2, 3 and 1: the turns go around |
| M3 | the client gives the incorrect Final Answer `[1, 3]`, position 2 guesses `[3, 9]`, and position 3 gives the Final Answer `[1, 2]` | The client is `Eliminated` and never asked again. The engine shows `3` for them. Position 3 is the `Winner` after 3 turns |
| M4 | the client guesses, and then positions 2 and 3 each give an incorrect Final Answer | The client is the `Winner` after 3 turns, as the last player left. They never gave a Final Answer |
| M5 | the client guesses, and position 2 gives the Final Answer `[1, 2]` | Position 2 is the `Winner` after 2 turns. The client is still `Active` |
| M6 | the client guesses, position 2 guesses `[3, 4]`, and position 3 gives the Final Answer `[1, 2]`. One client shows `3`, another shows `4` | The item shown to position 2 is the client's choice: `3`, then `4` |
| M7 | the smallest game: `globalSize 3`, `finalAnswerSetSize 1`, `playerCount 2`, `playerSetSize 1`, so the sets are `[1]`, `[2]` and `[3]`. The client guesses `[3]`, position 2 guesses `[2]`, and the client gives the Final Answer `[1]` | The client is the `Winner` after 3 turns. Each guess got its item shown |
| M8 | `randomInteger` is not fixed, and the client only guesses; 200 matches | Every match ends with exactly one `Winner` |

### 3.2 What the client knows

| # | Given | Then |
|---|---|---|
| K1 | the client's first turn | They hold `[3, 4]`, and know the 10 items of the Global Item Set and that the Final Answer Set has 2 items. Everyone is `Active`, no turn is finished, and the Final Answer Set is `Hidden` |
| K2 | the client's second turn, after they guessed `[5, 7]`, position 2 guessed `[7, 9]`, and position 3 gave the incorrect Final Answer `[1, 5]` | They see the `5` that position 2 showed them, and `Hidden` instead of the `7` that position 3 showed. They see `[1, 5]`, that it `Lost`, and that position 3 is `Eliminated`. The Final Answer Set is still `Hidden` |
| K3 | position 2 guesses `[3, 9]`, so the client has to respond | They get the guess, and they see that it is position 2's turn, so they know who is asking |
| K4 | the match of M2 is over | In `seenBy`, every player sees the Final Answer Set `[1, 2]` |

### 3.3 Opponents

`When` is always `randomOpponentAction([1, 2, ..., 10], 2, randomInteger)`.

| # | Given | Then |
|---|---|---|
| O1 | `randomInteger` is not fixed, 5000 calls | Between 800 and 1200 Final Answers (1000 expected). All the others are guesses |
| O2 | `randomInteger` always returns the lowest value, and then always the highest | The Final Answer `[1, 2]`, and then the guess `[10, 1]` |

### 3.4 Invalid input

| # | Given | Then |
|---|---|---|
| MI1 | the sizes of I1 to I6 in `item-distribution` | The same reasons. The client is never asked |
| MI2 | the client guesses `[]`, `[5, 5]`, `[5, 99]` and `[5]` | `Invalid`: guess must not be empty; duplicate item; item is not in the global item set; size differs from the Final Answer Set |
| MI3 | the client gives the Final Answer `[1]` | `Invalid`: size differs from the Final Answer Set |
| MI4 | the client guesses, position 2 guesses `[3, 9]`, and the client skips | `Invalid`: a matching item must be shown |
| MI5 | the client picks `GuessingResponseAction` on their turn | `Invalid`: this main action is not available |

### 3.5 Scale runs

| # | Given | When | Then |
|---|---|---|---|
| R1 | lists of global sizes, Final Answer Set sizes, player counts and Player Set sizes, and a client who only guesses | `runMatchScale` | One report row per combination; invalid ones are kept with their reason. Every completed one has exactly one `Winner` |
| R2 | R1 with a fixed `randomInteger` | run twice | Identical reports |

## 4. Pseudocode

```
record MatchConfig         = { globalSize, finalAnswerSetSize, playerCount, playerSetSize, clientActionFor, clientResponseFor }
record MatchScenarioResult = { status, reason, partition, clientStatus, winnerPosition, playedTurns, seenBy }
    # playedTurns: every turn with its full outcome, only for the report
    # seenBy: what each player sees when the match is over, from position 1 to N

OpponentTurnsPerFinalAnswer = 5      # on average, an opponent gives a Final Answer on 1 of these turns
```

### The scenario

```
function runMatchScenario(config, randomInteger):
    verdict = validateSetSizes(config)
    if verdict is Invalid:
        return invalidMatch(verdict.reason)

    partition = distributeItems(config, randomInteger)
    match = startMatch(config.playerCount, [GuessAction, FinalAnswerAction])
    try:
        while isMatchOver(match) is false:
            match = playNextMove(match, config, partition, randomInteger)
    catch InvalidMainAction, InvalidGuess, InvalidFinalAnswer or InvalidResponse as error:
        return invalidMatch(error.reason)

    return MatchScenarioResult {
        status: Completed,
        partition,
        clientStatus: status of the player at position 1,
        winnerPosition: position of the Winner (always present),
        playedTurns: match.playedTurns,
        seenBy: matchSeenBy(match, partition, position) for each position from 1 to config.playerCount
    }

function invalidMatch(reason):
    return MatchScenarioResult { status: Invalid, reason }

function playNextMove(match, config, partition, randomInteger):        # a main action, or a response while a sub turn is open
    position = the only one of positionsToAct(SequentialMainTurn, match)
    if match.subTurn is none:
        move = mainActionInMatch(match, config, partition, randomInteger)
    else:
        move = responseInMatch(match, config, partition, randomInteger)
    return submitMove(SequentialMainTurn, match, partition, position, move, randomInteger)
```

### The client and the opponents

```
function mainActionInMatch(match, config, partition, randomInteger):   # of the player whose main turn it is
    if match.currentPosition is equal to 1:                            # the client
        return config.clientActionFor(matchSeenBy(match, partition, 1))
    return randomOpponentAction(partition.globalItemSet, config.finalAnswerSetSize, randomInteger)

function responseInMatch(match, config, partition, randomInteger):     # of the player who is asked now
    if currentActor(match.subTurn) is equal to 1:                      # the client
        return config.clientResponseFor(matchSeenBy(match, partition, 1), copy of match.subTurn.mainMove)
    return randomChainedMove(match.subTurn, partition, randomInteger)

function randomOpponentAction(globalItemSet, finalAnswerSetSize, randomInteger):
    kind = GuessAction
    if randomInteger(1, OpponentTurnsPerFinalAnswer) is equal to 1:
        kind = FinalAnswerAction
    return ChosenAction { kind, move: pickRandomItems(globalItemSet, finalAnswerSetSize, randomInteger) }
```

### Scale runs

```
function runMatchScale(globalSizes, finalAnswerSetSizes, playerCounts, playerSetSizes, clientActionFor, clientResponseFor, randomInteger):
    report = empty list
    for each globalSize in globalSizes:
        for each finalAnswerSetSize in finalAnswerSetSizes:
            for each playerCount in playerCounts:
                for each playerSetSize in playerSetSizes:
                    config = { globalSize, finalAnswerSetSize, playerCount, playerSetSize, clientActionFor, clientResponseFor }
                    append runMatchScenario(config, randomInteger) to report
    return report
```

Notes:

- Values not listed in a `MatchScenarioResult` are `none`.
- `validateSetSizes` and `distributeItems` come from `item-distribution`. `startMatch`, `isMatchOver` and `matchSeenBy` come from `match`, and `positionsToAct` and `submitMove` come from `turn`. `SequentialMainTurn` comes from `sequential-main-turn`, `ChosenAction` comes from `main-turn`, `GuessAction` comes from `guess`, `FinalAnswerAction` comes from `final-answer`, `currentActor` and `randomChainedMove` come from `sub-turn`, and `pickRandomItems` comes from `randomness`.
- `randomOpponentAction` receives no Player Set and no Final Answer Set, so an opponent cannot cheat. To use a smarter opponent later, replace this function and the random response.
- A fixed `randomInteger` must let someone give a Final Answer at some point. If it always picks a guess and the client only guesses, the match never ends.
