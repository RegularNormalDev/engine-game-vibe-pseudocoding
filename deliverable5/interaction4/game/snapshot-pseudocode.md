# Snapshot: pseudocode

## 1. Responsibility

Turn a game session into plain data that a client can write down, and check that data and read it again when the game comes back.

## 2. Domain rules

### What a snapshot is

- A `Snapshot` is the data of a saved game: the whole game session at one moment. It has everything that the game needs to go on.
- It is only plain data: numbers, texts, `true` or `false`, `none`, lists and records. It has no functions, so a client can write it down in any form.
- The Engine only gives the data and reads it. Writing it down, keeping it and deleting it is up to the client.
- These functions are pure. `game-session` uses them to save a game and to bring it back (see `exportSession` and `restoreSession` there).

| What it has | Why |
|---|---|
| `version` | To notice a snapshot that has another form |
| `settings` | The game still follows them: the time limits, the limit of main turns, and whether the sets are shown at the end |
| `partition` | Every set of items |
| `match` | The players, whose turn it is, an open sub turn, the finished turns and the random state |
| `seats` | The seat of each position: the ID of its player, and its state, such as `Away` |
| `remainingTime` | How much time whoever must act now still has. `none` when they have no time limit, or when the game is over |
| `eventCount` | How many events the replay log of the game had at that moment. `none` when the game has no log |

- It does not have the current time, or when a time limit ends. Those only mean something while the game is running, and a saved game can wait for years.
- It does not say whether the game was paused, because an unfinished game always comes back paused.
- It does not have the replay log either (see `replay-log`). The client keeps the log next to it, and `eventCount` says which part of the log belongs to this moment.

### Names instead of functions

- The settings and the match have the main actions and the turn type, and those have functions. In a snapshot, each one is only its name (see `action` and `turn`).
- When the game comes back, the registry says which real action or turn type each name is (see `game-settings`).
- A chained action is not in the registry on its own: it comes with the main action that requires it. So the name of a chained action in the snapshot must be the one that its main action requires now.
- Every fixed word, such as `Active`, `PlayerSet`, `Show` or `AlwaysLowest`, is written as the text with that same word.
- So the form of a snapshot is part of the specification: an implementation in one language can go on with a game that was saved by another one.

### The version

- The version is 3 now. Version 2 had no number of events, and in version 1 the seats had no state. A snapshot with any other version is refused, because it could be read in the wrong way without anybody noticing.
- It goes up when the form of a snapshot changes, or the meaning of something in it. For example: a new field, another name for an action of the Engine, or another generator, because then the same random state would give other numbers.

### It is secret

- A snapshot has every set and the random state, and so the seed too. So it is as secret as the session: it is only for the client, and it never goes to a player during the game.

### What is checked

A snapshot comes from outside, so it can be damaged, or the Engine that reads it can be another one. These things are checked, in this order, and the first problem gives the reason:

1. Its version.
2. The registry (see `game-settings`), and that every name in the snapshot is in it.
3. The settings, with the same rules as for a new game (see `game-settings`).
4. The random state (see `randomness`).

`game-session` then checks the remaining time, because it knows which time limit applies.

The sets, the seats and the rest of the match are trusted. Only the client has the snapshot, and the Engine made it. So a client must not change it, and must protect it as it protects the session.

### What is still to review

| Rule | Where | Still to review |
|---|---|---|
| Where a match has an action | `matchWithNames`, `matchWithKinds`, `mainActionNamesIn` | In "we go", the moves that wait for the others have an action too, so they will need its name as well |

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into two kinds, tested differently:

- **Results (S, R, V):** the function returns a snapshot, or settings and a match with the real actions, or it says that a snapshot is `Valid`.
- **Invalid input (I):** the function returns `Invalid` with a reason, for a snapshot or a registry that cannot be used.
- **Precondition failures:** none here. `settingsWithKinds` and `matchWithKinds` are only used after `validateSnapshot`, so every name is in the registry.

Unless stated otherwise, the session is the one of the test cases of `game-session`: `completeGame([a, b, c])` with `globalSize: 10` and the seed `AlwaysLowest`. The registry is `engineRegistry()`.

`Ask` is a made-up main action that requires the made-up chained action `Reply`, as in `game-session`. Their names are `"Ask"` and `"Reply"`.

### 3.1 Results

**From a session to a snapshot**

`When` is `snapshotOf(session, none)` unless stated otherwise.

| # | Given | Then |
|---|---|---|
| S1 | a new session | The version is 3, and there are 0 events. The main actions are `"GuessAction"` and `"FinalAnswerAction"`, in the settings and in the match, and the turn type is `"SequentialMainTurn"`. The random state is `"AlwaysLowest"`. There is no open sub turn, no finished turn and no remaining time. All three seats are `"Present"` |
| S2 | position 1 guessed `[7, 9]`, and nobody has responded yet | The open sub turn has the main action `"GuessAction"` by position 1, and a `"GuessingResponseAction"` by position 2 and another by position 3. The guess is in it |
| S3 | a game with time limits, where position 1 guessed `[9, 10]` and everyone skipped, position 2 lost their turn, and position 3 gave the Final Answer `[1, 3]` | The three finished turns have `"GuessAction"`, `none` and `"FinalAnswerAction"`. Each one has its full outcome |
| S4 | the seed 5 | The random state is the seed 5 with the counter 11: 2 for the Final Answer Set, 6 for the Player Sets and 3 for the positions |
| S5 | S2 and S3 | There is no function in the snapshot. If it is written down as text and read again, it is the same |
| S6 | a snapshot of a new session, and then position 1 guesses in that session | The snapshot is the same as before: it is a copy |
| S7 | a new session, and `snapshotOf(session, 20)` | The remaining time is 20 |
| S8 | `completeGame([a, b])` with `botCount: 1`, where `a` is away and a bot replaced `b` | The seat of `a` is `"Away"`. The one of `b` is `"Bot"` and still has their ID. The one of the bot of the settings is `"Bot"`, and its ID is `none` |
| S9 | position 1 was away, so their turn passed | The finished turn has the outcome `"Away"`, and `none` as its action |
| S10 | a session where the log has 4 events, and one with no log | The number of events is 4, and then `none` |

**An example**

The settings are `completeGame([a, b])` with `finalAnswerSetSize: 1`, `playerSetSize: 1` and `createTimeLimits(30, 10)`. The seed is 5, and the game starts at 100. `b`, who is at position 1, guesses `[1]` at 110, and the game is saved at 114. So `a` has 6 left to respond. This is the whole snapshot:

```
Snapshot {
    version: 3,
    settings: GameSettings {
        playerIds: ["a", "b"], botCount: 0, chosenPositions: none,
        finalAnswerSetSize: 1, playerSetSize: 1, globalSize: none,
        mainActions: ["GuessAction", "FinalAnswerAction"], turnType: "SequentialMainTurn",
        timeLimits: TimeLimits { mainTurn: 30, response: 10 },
        mainTurnLimit: none, showSetsAtEnd: false
    },
    partition: Partition {
        globalItemSet: [1, 2, 3],
        subsets: [
            ItemSubset { kind: "FinalAnswerSet", items: [2], ownerPosition: none },
            ItemSubset { kind: "PlayerSet", items: [3], ownerPosition: 1 },
            ItemSubset { kind: "PlayerSet", items: [1], ownerPosition: 2 }
        ],
        remainingItemSet: []
    },
    match: MatchState {
        mainActions: ["GuessAction", "FinalAnswerAction"],
        players: [Player { position: 1, status: "Active" }, Player { position: 2, status: "Active" }],
        currentPosition: 1,
        subTurn: SubTurn {
            mainAction: Action { kind: "GuessAction", actorPosition: 1 },
            mainMove: [1],
            required: [Action { kind: "GuessingResponseAction", actorPosition: 2 }],
            moves: []
        },
        playedTurns: [],
        randomState: RandomState {
            seed: "0000000000000000000000000000000000000000000000000000000000000005",
            counter: 4
        }
    },
    seats: [
        Seat { playerId: "a", position: 2, state: "Present" },
        Seat { playerId: "b", position: 1, state: "Present" }
    ],
    remainingTime: 6,
    eventCount: 1
}
```

**From a snapshot to the real actions**

| # | Given | When | Then |
|---|---|---|---|
| R1 | the snapshots of S1, S2 and S3 | `settingsWithKinds(snapshot.settings, registry)` and `matchWithKinds(snapshot.match, registry)` | The same settings and the same match as in the session |
| R2 | S2, and a registry with the same main actions in another order, and with `Ask` added | the same | The same as in R1: only the names count |
| R3 | a session with `Ask` added to its main actions, where position 1 did `Ask`; and a registry with `Ask` added | the same | `Ask` works like any other action, and so does its `Reply` in the open sub turn |

**Valid snapshots**

`When` is always `validateSnapshot(snapshot, registry)`, and `Then` is always `Valid`.

| # | Given |
|---|---|
| V1 | the snapshots of S1 to S4, S8 and S9 |
| V2 | R2 and R3, each one with its registry |

### 3.2 Invalid input

`When` is always `validateSnapshot(snapshot, registry)`. The snapshot is the one of S1 with one change, unless stated otherwise.

| # | Given | Then |
|---|---|---|
| I1 | the versions 2, 4 and `none` | `Invalid`: this snapshot has another version, every time |
| I2 | the snapshot of R3, with `engineRegistry()` | `Invalid`: the main action Ask is not in the registry |
| I3 | the snapshot of S3, and a registry with only `FinalAnswerAction` | `Invalid`: the main action GuessAction is not in the registry |
| I4 | a registry with no turn types | `Invalid`: the turn type SequentialMainTurn is not in the registry |
| I5 | the snapshot of R3, and a registry where `Ask` requires `Vote` instead of `Reply`; and one where it requires nothing | `Invalid`: the chained action Reply is not in the registry, both times |
| I6 | a registry with `Ask` twice; and one where `Ask` has no `outcomeOf` | `Invalid`, with the reason that `validateRegistry` gives |
| I7 | settings with `botCount: -1`; with a time limit of 0; and with only `"GuessAction"` | `Invalid`, with the reason that `validateGameSettings` gives |
| I8 | a random state with the counter -1; and one with no counter | `Invalid`, with the reason that `validateRandomState` gives |

## 4. Pseudocode

```
SnapshotVersion = 3

record Snapshot = { version, settings, partition, match, seats, remainingTime, eventCount }
    # settings: the GameSettings, with a name for each main action and for the turn type
    # match: the MatchState, with a name for each kind of action
    # partition, seats: the ones of the session. The seats have their states
    # remainingTime: of whoever must act now, or none
    # eventCount: how many events the replay log had, or none when the game has no log
```

### From a session to a snapshot

```
function snapshotOf(session, remainingTime):
    eventCount = none
    if session.log is not none:
        eventCount = size(session.log.events)
    return Snapshot {
        version: SnapshotVersion,
        settings: settingsWithNames(session.settings),
        partition: copy of session.partition,
        match: matchWithNames(session.match),
        seats: copy of session.seats,
        remainingTime,
        eventCount
    }

function settingsWithNames(settings):
    return copy of settings with
        mainActions: name of each of settings.mainActions,
        turnType: settings.turnType.name

function matchWithNames(match):
    playedTurns = empty list
    for each turn in match.playedTurns:
        append copy of turn with action: actionWithName(turn.action) to playedTurns
    return copy of match with
        mainActions: name of each of match.mainActions,
        subTurn: subTurnWithNames(match.subTurn),
        playedTurns: playedTurns

function subTurnWithNames(subTurn):
    if subTurn is none:
        return none
    return copy of subTurn with
        mainAction: actionWithName(subTurn.mainAction),
        required: actionWithName(action) for each action in subTurn.required

function actionWithName(action):                     # none for a turn that was lost
    if action is none:
        return none
    return copy of action with kind: action.kind.name
```

### From a snapshot to the real actions

Each function gives back what the one with `Names` received. Every name is in the registry, because `validateSnapshot` checked it.

```
function settingsWithKinds(settings, registry):
    return copy of settings with
        mainActions: mainActionWithName(registry, name) for each name in settings.mainActions,
        turnType: turnTypeWithName(registry, settings.turnType)

function matchWithKinds(match, registry):
    playedTurns = empty list
    for each turn in match.playedTurns:
        append copy of turn with action: actionWithKind(turn.action, registry) to playedTurns
    return copy of match with
        mainActions: mainActionWithName(registry, name) for each name in match.mainActions,
        subTurn: subTurnWithKinds(match.subTurn, registry),
        playedTurns: playedTurns

function subTurnWithKinds(subTurn, registry):
    if subTurn is none:
        return none
    mainAction = actionWithKind(subTurn.mainAction, registry)
    return copy of subTurn with
        mainAction: mainAction,
        required: copy of action with kind: mainAction.kind.requires, for each action in subTurn.required

function actionWithKind(action, registry):           # a main action, or none
    if action is none:
        return none
    return copy of action with kind: mainActionWithName(registry, action.kind)

function mainActionWithName(registry, name):
    return the kind in registry.mainActions with this name, or none

function turnTypeWithName(registry, name):
    return the turn type in registry.turnTypes with this name, or none
```

### Checking a snapshot

```
function validateSnapshot(snapshot, registry):       # the first problem gives the reason
    if snapshot.version is not equal to SnapshotVersion:
        return Invalid "this snapshot has another version"
    verdict = validateRegistry(registry)
    if verdict is Invalid:
        return verdict
    verdict = validateNames(snapshot.settings.turnType, mainActionNamesIn(snapshot), registry)
    if verdict is Invalid:
        return verdict
    verdict = validateRequiredNames(snapshot.match.subTurn, registry)
    if verdict is Invalid:
        return verdict
    verdict = validateGameSettings(settingsWithKinds(snapshot.settings, registry))
    if verdict is Invalid:
        return verdict
    return validateRandomState(snapshot.match.randomState)

function validateNames(turnType, mainActions, registry):    # the name of a turn type, and the ones of some main actions
    if turnTypeWithName(registry, turnType) is none:
        return Invalid "the turn type " + turnType + " is not in the registry"
    for each name in mainActions:
        if mainActionWithName(registry, name) is none:
            return Invalid "the main action " + name + " is not in the registry"
    return Valid

function mainActionNamesIn(snapshot):                # every place where a main action is
    match = snapshot.match
    names = snapshot.settings.mainActions followed by match.mainActions
    for each turn in match.playedTurns:
        if turn.action is not none:
            append turn.action.kind to names
    if match.subTurn is not none:
        append match.subTurn.mainAction.kind to names
    return names

function validateRequiredNames(subTurn, registry):   # subTurn: the open one, with names, or none
    if subTurn is none:
        return Valid
    required = mainActionWithName(registry, subTurn.mainAction.kind).requires
    for each action in subTurn.required:
        if required is none or action.kind is not equal to required.name:
            return Invalid "the chained action " + action.kind + " is not in the registry"
    return Valid
```

Notes:

- `validateGameSettings` and `validateRegistry` come from `game-settings`, and `validateRandomState` comes from `randomness`.
- `GameSession` and `Seat` come from `game-session`, `Partition` comes from `item-collection`, `MatchState` and `PlayedTurn` come from `match`, `SubTurn` comes from `sub-turn`, and `Action` comes from `action`.
- `replay-log` uses `settingsWithNames`, `settingsWithKinds`, `mainActionWithName` and `validateNames` too, because a log has names instead of functions as well.
- This module does not look inside a move or an outcome. The action says what they are, and they are plain data (see the blueprint of `action`).
- The names of the players are not here, because the Engine does not know them. A client that needs them keeps them next to the snapshot.
- `settings` has the settings as they were when the game started, so a client cannot change them by restoring a game with other ones.
