# Game Settings: pseudocode

## 1. Responsibility

Hold what a client chooses before a game starts, give one game ready to play, refuse settings that could not be played, and say which actions and turn types a saved game can have.

## 2. Domain rules

### The blocks

The settings are like Lego blocks. There is only one kind of game: a whole match, a tutorial of one action and a test of a new one only have different blocks. A client gives all of them, or takes the complete game and changes some:

| Block | What it is | Valid |
|---|---|---|
| `playerIds` | an ID for each player of the client, such as a UUID | at least one, all different |
| `botCount` | how many bots play too (see `bot`) | 0 or more |
| `chosenPositions` | the position of each player of the client, in the order of their IDs, or `none` for random positions | one for each ID, all different, from 1 to the number of players |
| `finalAnswerSetSize`, `playerSetSize` | items in the Final Answer Set, and in each Player Set | see `item-distribution` |
| `globalSize` | items in the Global Item Set, or `none` | all the sets must fit |
| `mainActions` | the main actions that a player can pick | at least one, complete (see `action`), and all with different names |
| `turnType` | how the main turns work (see `turn`) | one turn type |
| `timeLimits` | how long a player may take to act (see `turn`) | more than 0, or `none` |
| `mainTurnLimit` | how many main turns the game has at most, or `none` to play until somebody wins | at least 1, or `none` |
| `showSetsAtEnd` | whether every player of the client sees all the sets when the game is over | `true` or `false` |

- The number of players is the number of IDs and the bots together. It goes from 2 to 8. A game with only bots is refused.
- With `globalSize: none`, the Global Item Set has just enough items for every set, so nothing is left over. If the client gives a size, that one is used.
- Nothing else about a player is known here: an ID is only compared with the other IDs.
- Settings that break a rule return `Invalid` with a reason. They are never silently fixed.
- This is the only file of the Engine that names its main actions and its turn type. A new one is added here, and `game-session` does not change.

### When a game ends

- With `mainTurnLimit: none`, the game goes on until somebody wins, so it needs a main action that can end the match. Today, only the Final Answer can. With only guesses, the game would never end, so it is refused.
- With a limit, the game is over after that many main turns, with or without a winner. The main turn of any player counts as one, also the one of a bot, and one that was lost because the time ran out or the player was away.
- If somebody wins before the limit, the game is over there.

### Positions

- Random positions are the fair choice for a match. Chosen ones are useful for a tutorial or a test: position 1 has the first main turn, and position 2 is the first who must respond to it.
- The client only chooses for its own players. The bots take the other positions.
- A game is accepted even if a player of the client never gets to act, for example with only Final Answers, 1 main turn and position 2. It does no harm, and the client chose it.

### The complete game

- `completeGame` is a whole match with every main action of the Engine and `SequentialMainTurn`, "I go, you go". It has no bots, no time limit and no limit of main turns, the positions are random, and nobody sees the sets of the others at the end.
- It is the shortest one for now: 2 items for each player and 2 in the Final Answer Set. With 4 players, that is 10 items.
- It is the only game that is ready to play. For any other one, a client changes some blocks of it.

### Examples

These are not part of the Engine. They show what a client can build:

| Game | The blocks that change in `completeGame([a])` |
|---|---|
| A whole match against 3 bots | `botCount: 3` |
| A tutorial of the guess: `a` guesses, and 3 bots respond | `botCount: 3`, `mainActions: [GuessAction]`, `chosenPositions: [1]`, `mainTurnLimit: 1`, `showSetsAtEnd: true` |
| A tutorial of the guessing response: a bot guesses, and `a` is the first to respond | the same, with `chosenPositions: [2]` |
| Only Final Answers, until somebody wins | `botCount: 3`, `mainActions: [FinalAnswerAction]` |
| A few turns with a new action | `botCount: 3`, `mainActions: [GuessAction, the new one]`, `mainTurnLimit: 4` |

### New main actions

- A client can add its own main action to `mainActions`, with its chained action if it needs one. No file of the Engine changes.
- The settings are refused if the action is incomplete, before anything starts. So it needs a name too.
- Two main actions of a game cannot have the same name, because a saved game only has the names. The client gives its own action a name that no action of the Engine has. It never changes that name, so that the games already saved can come back.
- The functions of the action must be pure, as the blueprint of `action` says. So a random move only uses the random state that the function receives. The Engine cannot check that.

### The registry

- A saved game has the names of its main actions and of its turn type, and so has a replay log. The registry is where each name becomes the real one again (see `snapshot` and `replay-log`).
- `engineRegistry` gives everything that the Engine has. That is enough for a game that only uses it.
- For a game with other main actions, the client adds them to a copy of it. The registry can have more than the game needs, so one is enough for all the games of a client.
- Its main actions follow the same rules as the ones of the settings: at least one, complete, and all with different names. Its turn types have different names too.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (C, V):** the function returns settings, sizes or a registry, or it says that the settings or a registry are `Valid`.
- **Invalid input (I):** the function returns `Invalid` with a reason, for settings or a registry that break a rule.
- **Precondition failures:** none. The client chooses all the settings and gives the registry, so everything that can be unexpected is an invalid input.

The IDs are `a`, `b`, `c` and so on: any value works. `Four` is `completeGame([a, b, c, d])`. "With" means a copy of those settings where only that block is different.

`Ask` is a made-up main action, complete, that requires the made-up chained action `Reply` and cannot end a match. `Dare` is the same, but it can end a match.

`Guess1` is a tutorial of the guess, with the smallest sizes: `completeGame([a])` with `botCount: 1`, `finalAnswerSetSize: 1`, `playerSetSize: 1`, `mainActions: [GuessAction]`, `chosenPositions: [1]`, `mainTurnLimit: 1` and `showSetsAtEnd: true`.

### 3.1 Results

**The complete game and its sizes**

| # | Given | When | Then |
|---|---|---|---|
| C1 | 4 IDs | `setSizesOf(Four)` | 4 players with 2 items each, 2 items in the Final Answer Set, and 10 in the Global Item Set |
| C2 | 3 IDs | `setSizesOf(completeGame([a, b, c]))` | 8 items in the Global Item Set: the total follows the other sizes |
| C3 | `Four` with `finalAnswerSetSize: 3` | `setSizesOf` | 11 items |
| C4 | `Four` with `finalAnswerSetSize: 3` and `globalSize: 15` | `setSizesOf` | 15 items, so 4 are left over |
| C5 | `Four` | its other blocks | A guess and a Final Answer, `SequentialMainTurn`, no bots, random positions, no time limit, no limit of main turns, and the sets are not shown at the end |
| C6 | `completeGame([a])` with `botCount: 3` | `setSizesOf` | The same as C1: a bot counts as a player |
| C7 | `Guess1` | `setSizesOf` | 2 players and 3 items, the smallest game |
| C8 | nothing | `engineRegistry()` | The main actions `"GuessAction"`, which requires `"GuessingResponseAction"`, and `"FinalAnswerAction"`. The turn type `"SequentialMainTurn"`. These names are the same in every language |

**Valid settings**

`When` is `validateGameSettings(settings)`, or `validateRegistry(registry)` when a registry is given. `Then` is always `Valid`.

| # | Given |
|---|---|
| V1 | `completeGame` with 2, 3, 4, 5, 6, 7 and 8 IDs |
| V2 | `Four` with only `FinalAnswerAction` |
| V3 | `Four` with `Ask` added to its main actions |
| V4 | `Four` with only `Dare`: a new action is enough, if it can end a match |
| V5 | `Four` with `createTimeLimits(30, 10)` |
| V6 | `Guess1`, and `Guess1` with `chosenPositions: [2]`: nobody can win with a guess, but there is a limit of main turns |
| V7 | `Guess1` with only `Ask`, and with both `GuessAction` and `Ask` |
| V8 | `Guess1` with only `FinalAnswerAction` and `chosenPositions: [2]`: `a` never gets to act, and that is accepted |
| V9 | `completeGame([a])` with 1, 2, 3, 4, 5, 6 and 7 bots |
| V10 | `completeGame([a, b])` with `botCount: 2` and `chosenPositions: [4, 1]`: friends and bots in one game |
| V11 | `Four` with `mainTurnLimit: 6`: it can end after 6 main turns, or before with a winner |
| V12 | 2 players and `finalAnswerSetSize: 4`, with 1 item for each player and `globalSize: 6`: every item is in a set |
| V13 | `Four` with `Ask` and `Dare` added: both require `Reply`, and only the names of main actions must be different |
| V14 | `engineRegistry()`, and the same with `Ask` and `Dare` added to its main actions |

### 3.2 Invalid input

`When` is `validateGameSettings(settings)`, or `validateRegistry(registry)` when a registry is given.

| # | Given | Then |
|---|---|---|
| I1 | `completeGame` with 1 ID | `Invalid`: at least 2 players are needed |
| I2 | `completeGame` with 9 IDs, and `completeGame([a])` with `botCount: 8` | `Invalid`: at most 8 players can play |
| I3 | `completeGame([a, b, a])` | `Invalid`: repeated player ID |
| I4 | `Four` with `finalAnswerSetSize: 3` and `globalSize: 10`; and V12 with `globalSize: 5` | `Invalid`: not enough items for every set |
| I5 | `Four` with no main actions | `Invalid`: at least one main action is needed |
| I6 | `Four` with only `GuessAction` | `Invalid`: without a limit of main turns, some main action must be able to end the match |
| I7 | `Four` with `Ask` added, but without its `outcomeOf` | `Invalid`: the main action is incomplete |
| I8 | `Four` with `GuessingResponseAction` added | `Invalid`: only a main action can be picked |
| I9 | `Four` with a time limit of 0 for the main turn, and with one of 0 for a response | `Invalid`: a time limit must be more than 0 |
| I10 | `Four` with no turn type | `Invalid`: a turn type is needed |
| I11 | `completeGame` with no IDs and `botCount: 4` | `Invalid`: at least one player of the client is needed |
| I12 | `Four` with `botCount: -1` | `Invalid`: the number of bots must be 0 or more |
| I13 | `Four` with `chosenPositions: [1, 2, 3]` | `Invalid`: each player of the client needs a position |
| I14 | `Four` with `chosenPositions: [1, 2, 2, 4]` | `Invalid`: repeated position |
| I15 | `Four` with `chosenPositions: [1, 2, 3, 5]`, and with `[0, 1, 2, 3]` | `Invalid`: a position goes from 1 to the number of players |
| I16 | `Guess1` with `mainTurnLimit: 0` | `Invalid`: a game has at least 1 main turn |
| I17 | `Four` with `Ask` added, but without its name | `Invalid`: the main action is incomplete |
| I18 | `Four` with `Ask` and `Dare` added, where the name of `Dare` is `"Ask"` too; and `Four` with `GuessAction` twice | `Invalid`: repeated name of a main action, both times |
| I19 | `engineRegistry()` with `Ask` added twice; with no main actions; and with `Ask` added, but without its `outcomeOf` | `Invalid`: repeated name of a main action; at least one main action is needed; and the main action is incomplete |
| I20 | `engineRegistry()` with `SequentialMainTurn` twice | `Invalid`: repeated name of a turn type |

## 4. Pseudocode

```
record GameSettings = { playerIds, botCount, chosenPositions, finalAnswerSetSize, playerSetSize, globalSize,
                        mainActions, turnType, timeLimits, mainTurnLimit, showSetsAtEnd }
    # chosenPositions: one for each of playerIds, in the same order, or none when they are random
    # globalSize: none when the total follows the other sizes
    # mainTurnLimit: none when the game goes on until somebody wins

record Registry     = { mainActions, turnTypes }       # two lists: what a saved game or a replay log can have

function engineRegistry():                             # everything that the Engine has
    return Registry { mainActions: [GuessAction, FinalAnswerAction], turnTypes: [SequentialMainTurn] }

function completeGame(playerIds):                      # a whole match, the shortest one for now
    return GameSettings {
        playerIds,
        botCount: 0,
        chosenPositions: none,
        finalAnswerSetSize: 2,
        playerSetSize: 2,
        globalSize: none,
        mainActions: engineRegistry().mainActions,
        turnType: SequentialMainTurn,
        timeLimits: createTimeLimits(),                # no time limit
        mainTurnLimit: none,
        showSetsAtEnd: false
    }

function setSizesOf(settings):
    playerCount = size(settings.playerIds) + settings.botCount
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
function validateGameSettings(settings):               # the first rule that is broken gives the reason
    verdict = validatePlayers(settings)
    if verdict is Invalid:
        return verdict
    verdict = validateSetSizes(setSizesOf(settings))
    if verdict is Invalid:
        return verdict
    verdict = validatePositions(settings)
    if verdict is Invalid:
        return verdict
    verdict = validateMainActions(settings.mainActions)
    if verdict is Invalid:
        return verdict
    return validateTurns(settings)

function validatePlayers(settings):                    # how many there are is checked with the sizes
    if settings.playerIds is empty:
        return Invalid "at least one player of the client is needed"
    if settings.playerIds contains a duplicate:
        return Invalid "repeated player ID"
    if settings.botCount < 0:
        return Invalid "the number of bots must be 0 or more"
    return Valid

function validatePositions(settings):
    positions = settings.chosenPositions
    if positions is none:                              # they are random
        return Valid
    if size(positions) is not equal to size(settings.playerIds):
        return Invalid "each player of the client needs a position"
    if positions contains a duplicate:
        return Invalid "repeated position"
    if any position in positions is less than 1 or more than setSizesOf(settings).playerCount:
        return Invalid "a position goes from 1 to the number of players"
    return Valid

function validateMainActions(mainActions):
    if mainActions is empty:
        return Invalid "at least one main action is needed"
    for each mainAction in mainActions:
        verdict = validateMainAction(mainAction)
        if verdict is Invalid:
            return verdict
    if two of mainActions have the same name:
        return Invalid "repeated name of a main action"
    return Valid

function validateTurns(settings):                      # how the turns work, and that the game can end
    if settings.turnType is none:
        return Invalid "a turn type is needed"
    for each limit in [settings.timeLimits.mainTurn, settings.timeLimits.response]:
        if limit is not none and limit <= 0:
            return Invalid "a time limit must be more than 0"

    if settings.mainTurnLimit is none:
        if no mainAction in settings.mainActions has canEndMatch:
            return Invalid "without a limit of main turns, some main action must be able to end the match"
        return Valid
    if settings.mainTurnLimit < 1:
        return Invalid "a game has at least 1 main turn"
    return Valid
```

### Checking a registry

```
function validateRegistry(registry):
    verdict = validateMainActions(registry.mainActions)
    if verdict is Invalid:
        return verdict
    if two of registry.turnTypes have the same name:
        return Invalid "repeated name of a turn type"
    return Valid
```

Notes:

- `GuessAction` comes from `guess`, `FinalAnswerAction` comes from `final-answer`, `SequentialMainTurn` comes from `sequential-main-turn`, and `createTimeLimits` comes from `turn`.
- `SetSizes` and `validateSetSizes` come from `item-distribution`, and `validateMainAction` comes from `action`. Each rule is checked by the module that owns it.
- `snapshot` uses `validateRegistry` and `validateGameSettings` when a saved game comes back, so a saved game follows the same rules as a new one. `replay-log` uses `validateRegistry` too.
- After one broken rule is fixed, another one can still be broken.
- To change a block, a client makes a copy of the settings. Nothing here changes the settings it receives.
