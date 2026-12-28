# Game Settings: pseudocode

## 1. Responsibility

Hold what a client chooses before a game starts, give two games ready to play, and refuse settings that could not be played.

## 2. Domain rules

### The blocks

The settings are like Lego blocks. A client gives all of them, or takes a ready game and changes some:

| Block | What it is | Valid |
|---|---|---|
| `playerIds` | an ID for each player of the client, such as a UUID | all different |
| `enginePlayers` | how many positions the Engine plays | 0 in a whole match; at least 1 in an isolated game |
| `finalAnswerSetSize`, `playerSetSize` | items in the Final Answer Set, and in each Player Set | see `item-distribution` |
| `globalSize` | items in the Global Item Set, or `none` | all the sets must fit |
| `mainActions` | the main actions that a player can pick | at least one, and complete (see `action`) |
| `turnType` | how the main turns work (see `turn`) | one turn type |
| `timeLimits` | how long a player may take to act (see `turn`) | more than 0, or `none` |
| `isolatedRole` | `none` in a whole match. In an isolated game, what the client does | `none`, `Main` or `Chained` |

- The number of players is the number of IDs, and also the players of the Engine if there are any. It goes from 2 to 8.
- With `globalSize: none`, the Global Item Set has just enough items for every set, so nothing is left over. If the client gives a size, that one is used.
- Nothing else about a player is known here: an ID is only compared with the other IDs.
- Settings that break a rule return `Invalid` with a reason. They are never silently fixed.
- This is the only file of the Engine that names its main actions and its turn type. A new one is added here, and `game-session` does not change.

### The complete game

- `completeGame` is a whole match with every main action of the Engine and `SequentialMainTurn`, "I go, you go". It has no time limit.
- It is the shortest one for now: 2 items for each player and 2 in the Final Answer Set. With 4 players, that is 10 items.
- Any block can be changed. For example, `copy of completeGame(playerIds) with finalAnswerSetSize: 3`.

### New main actions

- A client can add its own main action to `mainActions`, with its chained action if it needs one. No file of the Engine changes.
- The settings are refused if the action is incomplete, before anything starts.

### A whole match

- Somebody must be able to win, so at least one of its main actions can end a match. With only guesses, the match would never end.
- Every player sends their own moves, so the Engine plays no position.

### An isolated game

- `isolatedGame` plays one main action on its own, with its chained action if it has one. It is a tutorial for a player, or a test of a new action.
- It ends after one main turn, so the action does not have to be able to end a match.
- The client plays one position, and the Engine plays all the others, at random. There are 1 or more of them.
- The role says what the client does: `Main`, the main action, or `Chained`, the chained action that it requires. So the guess and the guessing response are the same game with another role.
- The role `Chained` needs a main action that requires a chained one.
- It has the smallest sizes: 2 players with 1 item each, and 1 item in the Final Answer Set. It has no time limit. The client can change both, like any other block.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (C, S, V):** the function returns settings or sizes, or it says that the settings are `Valid`.
- **Invalid input (I):** the function returns `Invalid` with a reason, for settings that break a rule.
- **Precondition failures:** none. The client chooses all the settings, so everything that can be unexpected is an invalid input.

The IDs are `a`, `b`, `c` and so on: any value works. `Four` is `completeGame([a, b, c, d])`. "With" means a copy of those settings where only that block is different.

`Ask` is a made-up main action, complete, that requires the made-up chained action `Reply` and cannot end a match. `Dare` is the same, but it can end a match.

### 3.1 Results

**The complete game**

| # | Given | When | Then |
|---|---|---|---|
| C1 | 4 IDs | `setSizesOf(Four)` | 4 players with 2 items each, 2 items in the Final Answer Set, and 10 in the Global Item Set |
| C2 | 3 IDs | `setSizesOf(completeGame([a, b, c]))` | 8 items in the Global Item Set: the total follows the other sizes |
| C3 | `Four` with `finalAnswerSetSize: 3` | `setSizesOf` | 11 items |
| C4 | `Four` with `finalAnswerSetSize: 3` and `globalSize: 15` | `setSizesOf` | 15 items, so 4 are left over |
| C5 | `Four` | its other blocks | A guess and a Final Answer, `SequentialMainTurn`, no time limit, no player of the Engine, and no role |

**An isolated game**

| # | Given | When | Then |
|---|---|---|---|
| S1 | `GuessAction` and the role `Main` | `isolatedGame(a, GuessAction, Main)` | One ID and one player of the Engine. `setSizesOf` gives 2 players with 1 item each, 1 item in the Final Answer Set, and 3 in total. The guess is the only main action |
| S2 | `GuessAction` and the role `Chained` | `isolatedGame(a, GuessAction, Chained)` | The same as S1, with the other role |
| S3 | S1 with `enginePlayers: 3` | `setSizesOf` | 4 players and 5 items |

**Valid settings**

`When` is always `validateGameSettings(settings)`, and `Then` is always `Valid`.

| # | Given |
|---|---|
| V1 | `completeGame` with 2, 3, 4, 5, 6, 7 and 8 IDs |
| V2 | `Four` with only `FinalAnswerAction` |
| V3 | `Four` with `Ask` added to its main actions |
| V4 | `Four` with only `Dare`: a new action is enough, if it can end a match |
| V5 | `Four` with `createTimeLimits(30, 10)` |
| V6 | S1 and S2: nobody can win with a guess, but an isolated game does not need it |
| V7 | `isolatedGame(a, FinalAnswerAction, Main)` |
| V8 | `isolatedGame(a, Ask, Main)` and `isolatedGame(a, Ask, Chained)` |

### 3.2 Invalid input

`When` is always `validateGameSettings(settings)`.

| # | Given | Then |
|---|---|---|
| I1 | `completeGame` with 1 ID | `Invalid`: at least 2 players are needed |
| I2 | `completeGame` with 9 IDs | `Invalid`: at most 8 players can play |
| I3 | `completeGame([a, b, a])` | `Invalid`: repeated player ID |
| I4 | `Four` with `finalAnswerSetSize: 3` and `globalSize: 10` | `Invalid`: not enough items for every set |
| I5 | `Four` with no main actions | `Invalid`: at least one main action is needed |
| I6 | `Four` with only `GuessAction` | `Invalid`: no main action can end the match |
| I7 | `Four` with `Ask` added, but without its `outcomeOf` | `Invalid`: the main action is incomplete |
| I8 | `Four` with `GuessingResponseAction` added | `Invalid`: only a main action can be picked |
| I9 | `Four` with a time limit of 0 for the main turn, and with one of 0 for a response | `Invalid`: a time limit must be more than 0 |
| I10 | `Four` with no turn type | `Invalid`: a turn type is needed |
| I11 | `completeGame([a, b, c])` with `enginePlayers: 1` | `Invalid`: the Engine only plays in an isolated game |
| I12 | `isolatedGame(a, FinalAnswerAction, Chained)` | `Invalid`: this main action requires no chained action |
| I13 | S1 with both `GuessAction` and `FinalAnswerAction` | `Invalid`: an isolated game has one main action |
| I14 | S1 with two IDs | `Invalid`: an isolated game has one player of the client |
| I15 | S1 with `enginePlayers: 0` | `Invalid`: at least 2 players are needed |
| I16 | S1 with `enginePlayers: 8` | `Invalid`: at most 8 players can play |

## 4. Pseudocode

```
record GameSettings = { playerIds, enginePlayers, finalAnswerSetSize, playerSetSize, globalSize,
                        mainActions, turnType, timeLimits, isolatedRole }
    # globalSize: none when the total follows the other sizes
    # isolatedRole: none in a whole match. Main | Chained in an isolated game

function completeGame(playerIds):                      # a whole match, the shortest one for now
    return GameSettings {
        playerIds,
        enginePlayers: 0,
        finalAnswerSetSize: 2,
        playerSetSize: 2,
        globalSize: none,
        mainActions: [GuessAction, FinalAnswerAction],
        turnType: SequentialMainTurn,
        timeLimits: createTimeLimits(),                # no time limit
        isolatedRole: none
    }

function isolatedGame(playerId, mainAction, role):     # one main action on its own; role: Main | Chained
    return copy of completeGame([playerId]) with
        enginePlayers: 1,
        finalAnswerSetSize: 1,
        playerSetSize: 1,
        mainActions: [mainAction],
        isolatedRole: role

function setSizesOf(settings):
    playerCount = size(settings.playerIds) + settings.enginePlayers
    globalSize = settings.globalSize
    if globalSize is none:
        globalSize = settings.finalAnswerSetSize + playerCount * settings.playerSetSize    # nothing is left over
    return SetSizes {
        globalSize,
        finalAnswerSetSize: settings.finalAnswerSetSize,
        playerCount,
        playerSetSize: settings.playerSetSize
    }
```

### Checking the settings

```
function validateGameSettings(settings):
    verdict = validateBlocks(settings)
    if verdict is Invalid:
        return verdict
    if settings.isolatedRole is none:
        return validateWholeMatch(settings)
    return validateIsolatedGame(settings)

function validateBlocks(settings):                     # what every game needs
    if settings.playerIds contains a duplicate:
        return Invalid "repeated player ID"

    verdict = validateSetSizes(setSizesOf(settings))
    if verdict is Invalid:
        return verdict

    if settings.mainActions is empty:
        return Invalid "at least one main action is needed"
    for each mainAction in settings.mainActions:
        verdict = validateMainAction(mainAction)
        if verdict is Invalid:
            return verdict

    if settings.turnType is none:
        return Invalid "a turn type is needed"
    for each limit in [settings.timeLimits.mainTurn, settings.timeLimits.response]:
        if limit is not none and limit <= 0:
            return Invalid "a time limit must be more than 0"
    return Valid

function validateWholeMatch(settings):
    if settings.enginePlayers is not equal to 0:
        return Invalid "the Engine only plays in an isolated game"
    if no mainAction in settings.mainActions has canEndMatch:
        return Invalid "no main action can end the match"
    return Valid

function validateIsolatedGame(settings):
    if size(settings.playerIds) is not equal to 1:
        return Invalid "an isolated game has one player of the client"
    if size(settings.mainActions) is not equal to 1:
        return Invalid "an isolated game has one main action"
    if settings.isolatedRole is Chained and the only one of settings.mainActions requires none:
        return Invalid "this main action requires no chained action"
    return Valid
```

Notes:

- `GuessAction` comes from `guess`, `FinalAnswerAction` comes from `final-answer`, `SequentialMainTurn` comes from `sequential-main-turn`, and `createTimeLimits` comes from `turn`.
- `SetSizes` and `validateSetSizes` come from `item-distribution`, and `validateMainAction` comes from `action`. Each rule is checked by the module that owns it.
- The first rule that is broken gives the reason. Another one can still be broken after that one is fixed.
- To change a block, a client makes a copy of the settings. Nothing here changes the settings it receives.
