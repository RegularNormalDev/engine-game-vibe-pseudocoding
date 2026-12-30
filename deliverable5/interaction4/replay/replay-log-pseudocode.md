# Replay Log: pseudocode

## 1. Responsibility

Hold what is needed to play a game again from the start, and check that a log can be used.

## 2. Domain rules

### What a replay log is

- The same settings, the same seed and the same calls at the same times always give the same game (see `game-session`). So a `ReplayLog` only has those, and nothing that follows from them.
- It is only plain data, with names instead of functions, like a snapshot (see `snapshot`). So a client can write it down in any form.
- These functions are pure. `game-session` uses them to write the log of its game, and `replay` plays a log again.

| What it has | Why |
|---|---|
| `version` | To notice a log of other rules, or with another form |
| `seed` | Every random choice of the game follows from it |
| `settings` | The blocks that the client chose, with names, and with player numbers instead of IDs |
| `startedAt` | The current time when the game started, because the first time limit counts from there |
| `events` | What happened after that, in order |

### Events

- An event is something that a replay cannot work out on its own:

| Event | When | What it has |
|---|---|---|
| `MoveSent` | a move of a player was accepted | the player, the move, and the name of the main action if it is a main move |
| `Paused`, `Resumed` | the client paused or resumed the game | |
| `MarkedAway`, `MarkedPresent`, `ReplacedWithBot`, `SeatReclaimed` | the client changed a seat | the player |
| `TimeExpired` | a time limit had ended when a call noticed it | |
| `Restored` | an unfinished game came back from a snapshot | the remaining time |

- Every event has the current time of its call, except `Restored`: a game comes back paused, so no time is running, and `restoreSession` does not receive any.
- `TimeExpired` is needed because the client decides when it calls. A time limit that ends at 130 can be noticed at 130 or at 500, and the next player gets their time from there. It goes before the event of the call that noticed it, with the same time. In that case a replay could work it out from that call, but it is always written, so there is only one rule, and a client can show it on its own.
- What follows from the other events is not in the log: the moves of the bots, the lost turns of players who are away, the responses of the Engine, and the pause when everyone is away.
- A call that was refused is not in the log, because it changed nothing. But if it noticed a time limit that had ended, that `TimeExpired` is there. A view and a `tick` are not in it either, for the same reason and with the same exception.

### Player numbers

- The log never has the ID of a player. It has a player number: 1 for the first ID that the client gave, 2 for the second one, and so on. It is not their position.
- The rules never use the ID itself, so the game is the same. The players can get the log when the game is over, and nobody should see the ID of another player there. The client knows who has which number.

### It is secret until the game is over

- The log has the seed, and so every set and every random choice. Until the game is over, it is as secret as the session: it is only for the client.
- When the game is over, the client can share it with the players. The Engine cannot tell what the client does with it, so this is a duty of the client.
- Whoever has the log can see every set and every move, also when the settings do not show the sets at the end. So sharing it is a choice of the client too.
- The seed of a shared log is not secret any more, so the client never starts another game with it.

### Next to a snapshot, and not in it

- A snapshot does not have the log. The client keeps both, and gives both back (see `restoreSession` in `game-session`).
- They break for different reasons. A log is played from the start, so a change of any rule can give another game. A snapshot has the result of what was played, so it goes on also after a rule has changed. Both depend on the generator, because the random state of a snapshot is a seed and a counter.
- So if a log cannot be used any more, the game can still come back without it.
- A log can be newer than the snapshot, because the first game went on. Then only the events that it had at the time of the snapshot count, and the others are cut off.
- A log of another game is refused, and so is one with fewer events than the snapshot had. But if a game came back twice from the same snapshot and went on in two ways, its two logs look alike. So the client keeps each log together with its own snapshots.

### The version

- The version is 1 now. A log with any other version is refused.
- It goes up when the form of a log changes, and also when the generator or any rule of the game changes. Otherwise an old log would show another game, without anybody noticing.
- The Engine cannot see a change in an action that a client added. The client must notice that itself.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into two kinds, tested differently:

- **Results (W, V):** the function returns a log, an event, a number or settings, or it says that a log is `Valid`.
- **Invalid input (I):** the function returns `Invalid` with a reason, for a log that cannot be used.
- **Precondition failures:** none here.

What the session writes, and when, is tested in `game-session`. `Ask` is a made-up main action that requires `Reply`, as there.

### 3.1 Results

| # | Given | When | Then |
|---|---|---|---|
| W1 | `completeGame([a, b, c])` and the seed 5 | `newLog(settings, seed, 100)` | The version is 1, the seed is the same text, and the start is at 100. The player IDs are `[1, 2, 3]`. The main actions and the turn type are names. There are no events |
| W2 | settings with the IDs `[x, y]`, and then with `[y, x]` | `playerNumberOf(settings, x)` for each | 1, and then 2 |
| W3 | no open sub turn | `moveEvent(2, match, the guess [7, 9], 105)` | `MoveSent` at 105 by player 2, with the action `"GuessAction"` and the move `[7, 9]` |
| W4 | an open sub turn | `moveEvent(3, match, Show 7, 106)` | `MoveSent` at 106 by player 3, with the move `Show 7` and no action |
| W5 | a log with 2 events | `logWithEvent(log, event)` | A log with 3 events, and the new one is the last. The log passed in still has 2 |
| W6 | no log | `logWithEvent(none, event)` | `none`: a game that came back without its log does not start a new one |
| W7 | a log with 5 events | `logUpTo(log, 3)`, `logUpTo(log, 0)` and `logUpTo(none, 3)` | The first 3 events, no events, and `none` |
| W8 | the example below | It is written down as text and read again | It is the same: there is no function in it |

**An example**

The settings are `completeGame([a, b])` with `finalAnswerSetSize: 1`, `playerSetSize: 1` and `createTimeLimits(30, 10)`, as in the example of `snapshot`. So `b` is at position 1. They guess `[1]`, and `a` does not respond in time. Then the game is paused for a while, and `a` wins. This is the whole log:

```
ReplayLog {
    version: 1,
    seed: "0000000000000000000000000000000000000000000000000000000000000005",
    settings: GameSettings {
        playerIds: [1, 2], botCount: 0, chosenPositions: none,
        finalAnswerSetSize: 1, playerSetSize: 1, globalSize: none,
        mainActions: ["GuessAction", "FinalAnswerAction"], turnType: "SequentialMainTurn",
        timeLimits: TimeLimits { mainTurn: 30, response: 10 },
        mainTurnLimit: none, showSetsAtEnd: false
    },
    startedAt: 100,
    events: [
        ReplayEvent { type: "MoveSent", now: 110, player: 2, action: "GuessAction", move: [1] },
        ReplayEvent { type: "TimeExpired", now: 120 },
        ReplayEvent { type: "Paused", now: 125 },
        ReplayEvent { type: "Resumed", now: 200 },
        ReplayEvent { type: "MoveSent", now: 210, player: 1, action: "FinalAnswerAction", move: [2] }
    ]
}
```

What an event does not have is `none`, and it is left out here. `replay` plays this log step by step in its test cases.

**Valid logs**

| # | Given | When | Then |
|---|---|---|---|
| V1 | the example, and the log of W1 | `validateLog(log, engineRegistry())` for each | `Valid` |
| V2 | a snapshot of the example game after its first 3 events, and the log with 3 events and with all 5 | `validateLogFor(snapshot, log, engineRegistry())` for each | `Valid`: the log can be newer |
| V3 | the same with the seed `AlwaysLowest` in both | the same | `Valid` |

### 3.2 Invalid input

| # | Given | When | Then |
|---|---|---|---|
| I1 | the example with the versions 0, 2 and `none` | `validateLog(log, registry)` | `Invalid`: this log has another version, every time |
| I2 | a log of a game with `Ask`, and `engineRegistry()` | `validateLog(log, registry)` | `Invalid`: the main action Ask is not in the registry |
| I3 | the example, where the action of the first event is `"Ask"` | `validateLog(log, engineRegistry())` | `Invalid`, with the same reason as in I2 |
| I4 | the example, and a registry with no turn types | `validateLog(log, registry)` | `Invalid`: the turn type SequentialMainTurn is not in the registry |
| I5 | V2 with another seed in the log, and with another time limit in its settings | `validateLogFor(snapshot, log, registry)` | `Invalid`: this log is of another game, both times |
| I6 | V2 with only 2 events in the log | `validateLogFor(snapshot, log, registry)` | `Invalid`: this log ends before the snapshot |
| I7 | a snapshot of a game with no log, and the example | `validateLogFor(snapshot, log, registry)` | `Invalid`: this snapshot is of a game with no log |

## 4. Pseudocode

```
LogVersion = 1

record ReplayLog   = { version, seed, settings, startedAt, events }
    # settings: the GameSettings, with names (see `snapshot`), and player numbers in playerIds
    # startedAt: the current time when the game started
    # events: a ReplayEvent for each one, in order
record ReplayEvent = { type, now, player, action, move, remainingTime }
    # type: MoveSent | Paused | Resumed | MarkedAway | MarkedPresent | ReplacedWithBot | SeatReclaimed | TimeExpired | Restored
    # now: the current time of the call. None only for Restored
    # player: the player number, for a move and for a seat
    # action, move: only for MoveSent. action is the name of the main action, or none for a move in a sub turn
    # remainingTime: only for Restored, and none if the game had no time limit
```

### Writing a log

```
function newLog(settings, seed, now):
    return ReplayLog {
        version: LogVersion,
        seed,
        settings: settingsWithNumbers(settingsWithNames(settings)),
        startedAt: now,
        events: empty list
    }

function settingsWithNumbers(settings):
    return copy of settings with playerIds: [1, 2, ..., size(settings.playerIds)]

function playerNumberOf(settings, playerId):         # 1 for the first ID that the client gave
    return the place of playerId in settings.playerIds, counted from 1

function moveEvent(player, match, move, now):        # match: before the move. player: the player number
    if match.subTurn is not none:
        return ReplayEvent { type: MoveSent, now, player, move: copy of move }
    return ReplayEvent { type: MoveSent, now, player, action: move.kind.name, move: copy of move.move }    # a ChosenAction

function logWithEvent(log, event):                   # none when the game has no log
    if log is none:
        return none
    return copy of log with events: log.events followed by [event]

function logUpTo(log, eventCount):                   # the log as it was after that many events
    if log is none:
        return none
    return copy of log with events: the first eventCount of log.events
```

### Checking a log

```
function validateLog(log, registry):                 # the first problem gives the reason
    if log.version is not equal to LogVersion:
        return Invalid "this log has another version"
    verdict = validateRegistry(registry)
    if verdict is Invalid:
        return verdict
    return validateNames(log.settings.turnType, mainActionNamesInLog(log), registry)

function mainActionNamesInLog(log):
    names = copy of log.settings.mainActions
    for each event in log.events:
        if event.action is not none:
            append event.action to names
    return names

function validateLogFor(snapshot, log, registry):    # that this log can go on with this snapshot, which is already checked
    verdict = validateLog(log, registry)
    if verdict is Invalid:
        return verdict
    if snapshot.eventCount is none:
        return Invalid "this snapshot is of a game with no log"
    if log.seed is not equal to seedOf(snapshot.match.randomState) or log.settings is not equal to settingsWithNumbers(snapshot.settings):
        return Invalid "this log is of another game"
    if size(log.events) < snapshot.eventCount:
        return Invalid "this log ends before the snapshot"
    return Valid
```

Notes:

- `settingsWithNames` and `validateNames` come from `snapshot`, `validateRegistry` comes from `game-settings`, and `seedOf` comes from `randomness`.
- `validateLog` does not check the settings, the seed or the events. `replay` does it by playing them: the game refuses what the rules do not allow.
- The fields of a `ReplayEvent` that are not written here are `none`.
- The move in the log is the one that the player sent, because a replay sends it again.
