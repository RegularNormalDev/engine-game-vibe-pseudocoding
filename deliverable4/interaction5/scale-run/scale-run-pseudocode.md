# Scale Run: pseudocode

## 1. Responsibility

Play the same game once for each combination of sizes, and report how each one went. It is only for testing.

## 2. Domain rules

### Only for testing

- The Engine does not need this module, and no rule of the game is here. Removing it would not change the Engine.
- It is one more client: it plays through `game-session`, like an app. Only its report looks inside the session, to have every set and every full outcome.

### The runs

- The game settings say what is played, block by block (see `game-settings`): a guess, the response to one, only Final Answers, a whole match, or a new action. So this module has only one kind of run, and a new action needs no change here.
- The sizes to try are four lists. There is one game, and one report, for each combination of them.
- To try a number of players, only the number of bots changes. The players of the client stay the same.
- A `globalSize` of `none` means that the total follows the other sizes, so nothing is left over.
- If the settings of a game are invalid, its report has the reason. If a move of the client is invalid, that game stops there, and its report also has the reason. The other games go on. Nothing is silently fixed.
- The test says how the client plays, with `clientMoveFor`. It receives the view of the player who must act, and every set of items, so a test can aim. A real player never sees the sets.
- Every game of a run starts with the same seed, the one of the run. So the same run always gives the same reports, if `clientMoveFor` also always chooses the same. Each game can be repeated on its own too.
- The time never passes in a run, so no time limit ever ends.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into kinds, tested differently:

- **Results (R):** every game is played to its end, and its report says how it went.
- **Invalid input (I):** the report of that game is `Invalid` with a reason.
- **Precondition failures:** none. `game-session` refuses the settings that are not valid.

`When` is always `runScale(settings, sizesToTry, clientMoveFor, seed)`, unless stated otherwise. If a case does not name a seed, every one gives what `Then` says.

`Guess` is `completeGame([a])` with only `GuessAction`, `chosenPositions: [1]` and `mainTurnLimit: 1`. `Six` are the sizes to try with 2, 3 and 4 players and with 10 and 20 items in total, 2 items for each player and 2 in the Final Answer Set: 6 combinations.

When `a` must respond and the case does not say how, they send the first of their allowed moves.

### 3.1 Results

| # | Given | Then |
|---|---|---|
| R1 | `Guess` and `Six`; `a` always guesses the Final Answer Set | 6 reports, one for each combination, all `Completed` after 1 main turn. Everyone skipped in all of them, and nobody won |
| R2 | `Guess` with `chosenPositions: [2]`, and `Six` | 6 reports, all `Completed` after 1 main turn. Position 1, a bot, guessed 2 items, and `a` was the first to respond |
| R3 | `completeGame([a])` with only `FinalAnswerAction` and `chosenPositions: [1]`, and `Six`; `a` gives the Final Answer Set | `a` is the only `Winner` in all 6, after 1 main turn |
| R4 | R3, but the Final Answer of `a` misses one correct item | In all 6, `a` is `Eliminated` and another position is the only `Winner` |
| R5 | `completeGame([a])` and `Six`; `a` only guesses | A whole match in all 6: each one has exactly one `Winner` |
| R6 | a made-up main action, `Ask`, that requires the made-up `Reply`; the settings of R1 and of R2 with only this action | 6 reports each time, all `Completed` after 1 main turn. Nothing in this module changed |
| R7 | `Guess`; 3 players and 2 items for each set, with `globalSize: none`, 8 and 11 | 3 reports, with 0, 0 and 3 items left over |
| R8 | the largest Final Answer Set: 4 items, 2 players with 1 item each, and 6 in total; R3 | `Completed`: `a` is the `Winner`, position 2 is still `Active`, and nothing is left over |
| R9 | `completeGame([a, b])` with only `GuessAction` and `mainTurnLimit: 1`; 2 and 3 players | 2 reports: the first with no bots, and the second with 1 |
| R10 | R5 with the seed 5, twice, where `a` makes the same guesses both times | Identical reports |
| R11 | any run | Each report has its sizes, every set, every main turn with its full outcome, and what each player of the client sees at the end |
| R12 | R6 with the seed `AlwaysLowest`, twice | Identical reports, with the sets as they were distributed: `[1, 2]` for the Final Answer Set, `[3, 4]` for position 1, and so on. If `Ask` counts how often it was played, the reports are different. If `Ask` changes a set, the sets are different. So a client can find an action that is not pure |
| R13 | one of the games of R10 on its own, with `runGame` and the seed 5 | The same report as in the run |

### 3.2 Invalid input

| # | Given | Then |
|---|---|---|
| I1 | `Guess`; 3 players, 2 items for each set, and 7 and 10 items in total | The first report is `Invalid`: not enough items for every set. The second one is `Completed` |
| I2 | `Guess`; 0, 1, 2, 8 and 9 players, with `globalSize: none` | `Invalid`: the number of bots must be 0 or more; `Invalid`: at least 2 players are needed; two `Completed`; `Invalid`: at most 8 players can play |
| I3 | `Guess` and `Six`; `a` guesses `[]` with 10 items, and a valid guess with 20 | 3 reports are `Invalid`: guess must not be empty. The other 3 are `Completed` |
| I4 | `Guess` without the limit of main turns, and `Six` | 6 reports, all `Invalid`: without a limit of main turns, some main action must be able to end the match |

## 4. Pseudocode

```
record SizesToTry = { globalSizes, finalAnswerSetSizes, playerCounts, playerSetSizes }    # four lists
record GameReport = { sizes, status, reason, partition, playedTurns, players, views }
    # status: Completed | Invalid
    # reason: only when it is Invalid. Then partition, playedTurns, players and views are none
    # playedTurns: every main turn with its full outcome
    # players: every player with their status, so also the Winner, if there is one
    # views: the SessionView of each player of the client at the end, in the order of their IDs

function runScale(settings, sizesToTry, clientMoveFor, seed):    # a list of GameReports
    reports = empty list
    for each globalSize in sizesToTry.globalSizes:
        for each finalAnswerSetSize in sizesToTry.finalAnswerSetSizes:
            for each playerCount in sizesToTry.playerCounts:
                for each playerSetSize in sizesToTry.playerSetSizes:
                    sized = copy of settings with
                        globalSize: globalSize,
                        finalAnswerSetSize: finalAnswerSetSize,
                        playerSetSize: playerSetSize,
                        botCount: playerCount - size(settings.playerIds)
                    append runGame(sized, clientMoveFor, seed) to reports
    return reports

function runGame(settings, clientMoveFor, seed):
    session = startGameSession(settings, 0, seed)                    # the time is always 0
    if session is Invalid:
        return invalidReport(settings, session.reason)

    while isGameOver(session) is false:
        position = the first of positionsToActIn(session)            # always a player of the client: the bots have already acted
        playerId = playerId of the Seat in session.seats at position
        view = viewFor(session, playerId, 0)
        move = clientMoveFor(view, copy of session.partition)
        answer = sendMove(session, playerId, move, 0)
        if answer is Invalid:
            return invalidReport(settings, answer.reason)

    return GameReport {
        sizes: setSizesOf(settings),
        status: Completed,
        partition: copy of session.partition,
        playedTurns: copy of session.match.playedTurns,
        players: copy of session.match.players,
        views: viewFor(session, playerId, 0) for each playerId in settings.playerIds
    }

function invalidReport(settings, reason):
    return GameReport { sizes: setSizesOf(settings), status: Invalid, reason }
```

Notes:

- `startGameSession`, `sendMove`, `viewFor`, `isGameOver` and `positionsToActIn` come from `game-session`, and `setSizesOf` comes from `game-settings`.
- Values not listed in a `GameReport` are `none`.
- A game always ends if the settings have a limit of main turns, or if somebody gives a Final Answer sooner or later. A bot does it on 1 of 5 main turns, on average.
- With no limit of main turns, no bots, and a client who only guesses, a game would never end. The test has to avoid it.
