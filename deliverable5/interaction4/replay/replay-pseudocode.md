# Replay: pseudocode

## 1. Responsibility

Play a game again from its replay log, up to any event, and give the session of that moment.

## 2. Domain rules

- A replay starts a game with the settings, the seed and the start time of the log. Then it makes the same calls again, one for each event, at the same times. So it uses the same rules as a real game, and has none of its own.
- The same log always gives the same game, in every language (see `randomness`).
- It can stop after any event, also before the first one. So a client can show a game step by step, forward and back: it asks for the session after 1 event, after 2, and so on.
- Each event brings everything that follows from it, such as the moves of the bots.
- The answer is a new session, like the one of that moment. The client sees it as in any game: it asks for the view of a player with `viewFor`. The time of that call is the one of the last event, or the start time when there is none. With a later one, a time limit could end that had not ended then.
- In a replay, the player IDs are the player numbers of the log. The rest of the session is the same: the sets, the positions, the match, the seat states, the pause and the remaining time. It also has the same log, up to that event.
- A replay changes nothing that it receives, and it has nothing to do with the real session. The session that it gives can even be played on in another way, and the first game does not change.
- A `Restored` event does what happened then: the game is saved and comes back. So it is paused, with the remaining time of the event. If the game was already paused when it was saved, nothing else changes.
- Like a saved game, a log needs a registry (see `game-settings`).
- If the game refuses an event, the log is damaged, or an action of the client has changed. Then there is no session, and the reason says which event it was. Nothing is skipped or fixed.
- The log of a game that is not over can be replayed too. It is only for the client, because the log is secret until then (see `replay-log`).

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into two kinds, tested differently:

- **Results (R):** the function returns the session after that many events.
- **Invalid input (I):** the function returns `Invalid` with a reason, for a log that cannot be played.
- **Precondition failures:** none here. A log comes from outside, so everything unexpected is an invalid input.

`Example` is the log in the test cases of `replay-log`. The registry is `engineRegistry()` unless stated otherwise.

### 3.1 Results

**The example, step by step**

`When` is `replay(Example, registry, eventCount)`. Player 2 is at position 1 and holds `[3]`, player 1 is at position 2 and holds `[1]`, and the Final Answer Set is `[2]`.

| # | Events | Then |
|---|---|---|
| R1 | 0 | 1 must act until 130. No turn is finished |
| R2 | 1 | Position 1 guessed `[1]`, and 2 must respond until 120 |
| R3 | 2 | The Engine showed `1` for position 2. It is their main turn, until 150 |
| R4 | 3 | The game is paused, and the remaining time is 25 |
| R5 | 4 | The game is not paused, and 2 must act until 225 |
| R6 | 5, and with no number | Position 2 gave the Final Answer `[2]` and is the `Winner`. The game is over |

**Any game**

| # | Given | When | Then |
|---|---|---|---|
| R7 | 150 games of `completeGame([a, b, c])` with `botCount: 1` and the time limits 30 and 10, with the seeds 1 to 150. The calls are moves, views, `tick`, `pause`, `resume` and the four seat calls, also ones that are refused. In the middle, the game is saved and comes back with its log | the log of each one is written down as text and read again, and then `replay` | The same session as the original, apart from the IDs. Its log is the same too |
| R8 | the games of R7, and the views of every player after each call | for each call, `replay` up to the last event that the log had then | The same views as in the original at that moment |
| R9 | `Example` | `replay`, twice, and then a move in one of the two sessions | Both were the same before that move. The other session and the log do not change |
| R10 | a game with `Ask`, and a registry with `Ask` added | `replay` | `Ask` works like any other action |
| R11 | L1 of `game-session`, where everyone is away | `replay` of its log | The game is paused: the pause is not in the log, but it follows from it |
| R12 | R1 and E1 of `game-session`, saved and restored with their logs | `replay` of each log | Paused both times, with the remaining time 20. In the first one, `Paused` had already stopped the time. In the second one, `Restored` does |
| R13 | `Example`, after 2 events | `viewFor(session, 1, 120)` | The view of player 1, who is at position 2: they hold `[1]` |

### 3.2 Invalid input

| # | Given | Then |
|---|---|---|
| I1 | a log that `validateLog` refuses, such as one with the version 2 | `Invalid`, with that reason |
| I2 | `Example` with the event counts -1, 1.5 and 6 | `Invalid`: the log has no such event, every time |
| I3 | `Example`, where player 1 sent the first move | `Invalid`: event 1 cannot be replayed: this player does not have to act now |
| I4 | `Example`, where the time of the second event is 115 | `Invalid`: event 2 cannot be replayed: no time limit had ended |
| I5 | `Example` with the third event left out | `Invalid`: event 3 cannot be replayed: this game is not paused |
| I6 | `Example` with an unknown type in its first event | `Invalid`: event 1 cannot be replayed: this event is not known |
| I7 | `Example` with a seed of 63 characters, and with `botCount: -1` | `Invalid`, with the reason that `startGameSession` gives |

## 4. Pseudocode

```
function replay(log, registry, eventCount = none):   # the GameSession after that many events, or Invalid with a reason
    verdict = validateLog(log, registry)
    if verdict is Invalid:
        return verdict
    if eventCount is none:
        eventCount = size(log.events)                # all of them
    if eventCount is not a whole number from 0 to size(log.events):
        return Invalid "the log has no such event"

    session = startGameSession(settingsWithKinds(log.settings, registry), log.startedAt, log.seed)
    if session is Invalid:
        return session
    for number from 1 to eventCount:                 # none when eventCount is 0
        next = sessionAfterEvent(session, log.events[number - 1], registry)
        if next is Invalid:
            return Invalid "event " + number + " cannot be replayed: " + next.reason
        session = next
    return session

function sessionAfterEvent(session, event, registry):    # Invalid when the game refuses the event
    if event.type is Restored:
        return restoreSession(snapshotOf(session, event.remainingTime), registry, session.log)
    answer = playEvent(session, event, registry)
    if answer is Invalid:
        return answer
    return session

function playEvent(session, event, registry):        # makes the call of this event again, and gives its answer
    if event.type is MoveSent:
        return sendMove(session, event.player, moveOfEvent(event, registry), event.now)
    if event.type is Paused:
        return pause(session, event.now)
    if event.type is Resumed:
        return resume(session, event.now)
    if event.type is MarkedAway:
        return markAway(session, event.player, event.now)
    if event.type is MarkedPresent:
        return markPresent(session, event.player, event.now)
    if event.type is ReplacedWithBot:
        return replaceWithBot(session, event.player, event.now)
    if event.type is SeatReclaimed:
        return reclaimSeat(session, event.player, event.now)
    if event.type is TimeExpired:
        if tick(session, event.now):
            return Valid
        return Invalid "no time limit had ended"
    return Invalid "this event is not known"

function moveOfEvent(event, registry):               # the move as the player sent it
    if event.action is none:
        return event.move                            # a move in a sub turn
    return ChosenAction { kind: mainActionWithName(registry, event.action), move: event.move }
```

Notes:

- `validateLog` comes from `replay-log`, `settingsWithKinds`, `snapshotOf` and `mainActionWithName` come from `snapshot`, and `ChosenAction` comes from `main-turn`. `startGameSession`, `sendMove`, `tick`, `restoreSession` and the other calls come from `game-session`.
- `playEvent` changes the session that it receives, as every call of a client does. That is only the session that `replay` has just made, so `replay` changes nothing that comes from outside.
- `game-session` does not use this file. It only writes the log, with `replay-log`. So the two do not depend on each other.
- For every event, the game is played from the start again. A game has few events, so this is fast. To go only forward, a client could keep the last session and use `sessionAfterEvent`.
