# Turn: pseudocode

## 1. Responsibility

Define what every turn has in common: who must act now, what happens with a move, when the turn is over, and what comes next.

## 2. Domain rules

### Ubiquitous language

| Term | Meaning |
|---|---|
| Turn | A time in which one or more players must act. |
| Main turn | The turn for a main action, such as a guess or a Final Answer (see `main-turn`). |
| Sub turn | The turn for a chained action, such as a guessing response. The main turn waits (see `sub-turn`). |
| Turn type | How the main turns work: how many players must act at the same time, when their moves are resolved, and who is next. |
| `SequentialMainTurn` | "I go, you go": one player must act, their move is resolved at once, and then the next player must act (see `sequential-main-turn`). |
| `SimultaneousMainTurn` | "We go": several players must act at the same time, and their moves stay hidden until all are in. It is only a name for now. |

### Rules

- Who must act now is always a list of positions, `positionsToAct`, even when only one player must act.
- Only a player on the list can submit a move. A move from anyone else raises `InvalidActor` and changes nothing.
- An invalid move raises the error of its own module and changes nothing. The player is still on the list, so they can try again.
- Nobody can pass on purpose. A player leaves the list when their move is accepted, when their time runs out, or when they are away.
- A turn is over when nobody is on its list. In a match, the next turn then starts at once, so the list of a match is empty only when the match is over.
- What comes next is in the match that a move returns: its list says who must act then.

### Main turns and sub turns

- A turn type only says how the main turns work. The sub turn is the same in every turn type, so this file runs it.
- While a sub turn is open, only its current actor must act. The main turn waits, whatever its type is.
- When a sub turn is over, the turn type says what comes next. That can be another main action that was waiting, so the turn type receives everything it needs to play one.

### Time limits

- A time limit is optional. There is one for the main turn and one for each response. By default both have the same value.
- The time of a player starts when they get on the list. An invalid move does not start it again.
- While the others respond to a guess, only the time of the player who must respond runs. The guesser has already acted.
- The rules have no clock. Whoever keeps the match (see `game-session`) compares the times, and calls `runOutOfTime` when a time limit has ended.
- When the time runs out in a main turn, the turn type decides what happens.
- When it runs out in a sub turn, the engine submits a random allowed move for the player. For a guess, this means that it never skips for a player who has a guessed item: it must show one.
- For that move, the engine uses the random state of the match, and the new match has the next one (see `randomness`).
- That move counts as the player's own. The others see it like any other move, as they do for an eliminated player.
- With no time limit, a turn waits for as long as a player takes.

### A player who is away

- These rules do not know who is away. Whoever keeps the match knows it (see `game-session`), and calls `playForAway` when a player who is away must act.
- What happens is the same as when the time runs out: the main turn is lost, or the engine submits a random allowed move in a sub turn. Only the outcome of a lost main turn is different: `Away` instead of `OutOfTime`. A game with no time limit has away players too, so one name for both would not be true.

### Blueprint

A file that defines a turn type states:

1. Who must act now in a main turn.
2. What happens with a move: whether it is resolved at once, or waits for the others.
3. What happens when a main turn is lost, because the time ran out or the player is away.
4. What comes next.

It gives them as a `TurnType`, together with a name. In a saved game and in a replay log, the name stands for the turn type, as it does for an action (see `snapshot`). Whoever runs a match only uses the functions of this file, so a new turn type needs no change there.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (T, L):** the function returns a new match or a time limit.
- **Invalid input (I):** an error is raised, and nothing changes.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

The turn type used here is made up, so no case depends on a real one. Its name is the word used here. In `Together`, everyone must act in each main turn, in any order. Its match has three more fields, `waiting`, `moves` and `lost`:

- `waiting` is the list of who must act.
- A move takes the player off `waiting` and is kept in `moves`. The move `bad` raises `InvalidMove`.
- When the turn is lost, `waiting` becomes empty, and `lost` keeps the outcome that says why.
- What comes next: nothing changes while someone is on `waiting`. When it is empty, the next turn starts, and all three must act again.

The match has 3 players, `waiting: [1, 2, 3]` and no moves, unless stated otherwise. "Submits" means `submitMove(Together, match, ...)`, and "must act" is what `positionsToAct(Together, match)` returns. When a case has several moves, each one is played on the match that the one before returned.

In T6 to T10, T13 and T15, a sub turn is open in that match: position 1 made a guess, and 2 and then 3 must respond. Position 2 holds `[5, 6]` and position 3 holds `[7, 8]`.

In T11 and T12, the turn type is `Waiting`, also made up. Player 2 has already submitted the guess `[7, 9]`, and it waits in the match. `Waiting` plays it as what comes next, or when the turn is lost.

### 3.1 Results

**Who must act, and what comes next**

| # | Given | When | Then |
|---|---|---|---|
| T1 | the match | player 2 submits `a` | 1 and 3 must act. The move of player 2 is kept |
| T2 | T1 | players 3 and 1 submit, in that order | The turn is over, with three moves. The next one starts, so 1, 2 and 3 must act |
| T3 | `waiting: [1]` | player 1 submits `a` | The turn is over, and the next one starts: one player on the list works in the same way |
| T4 | T1 | `runOutOfTime` | The turn is over, and the next one starts. Only the move of player 2 is kept, and `lost` is `OutOfTime` |
| T5 | the match | player 2 submits `a` | The match passed in still has `waiting: [1, 2, 3]` and no moves |
| T14 | T1 | `playForAway` | The same as T4, but `lost` is `Away` |

**While a sub turn is open**

| # | Given | When | Then |
|---|---|---|---|
| T6 | the guess is `[5, 6]` | nothing yet | Only 2 must act, although 1, 2 and 3 are on `waiting`: the main turn waits |
| T7 | the guess is `[7, 9]` | player 2 submits `Skip` | Only 3 must act |
| T8 | the guess is `[5, 6]` | player 2 submits `Show 5` | The sub turn is over and the turn of the guess is kept. `Together` says what comes next: 1, 2 and 3 must act |
| T9 | the guess is `[5, 6]`; the random state is `AlwaysLowest` in one match and `AlwaysHighest` in another | `runOutOfTime` | The engine shows `5` in the first match and `6` in the second. `waiting` is the same: the time that ran out is not the one of the main turn |
| T10 | the guess is `[7, 9]` | `runOutOfTime` | The engine skips, because position 2 has neither item. Only 3 must act |
| T13 | the guess is `[5, 6]`; the seed 5 | `runOutOfTime`, twice on this same match | The engine shows `6` both times, and both new matches have the same next random state. In the match passed in, the counter is still 0 |
| T15 | the matches of T9 and T10 | `playForAway` for each | The same new matches as with `runOutOfTime`: the engine responds in the same way, and nothing says why |

**When a main action was waiting**

| # | Given | When | Then |
|---|---|---|---|
| T11 | player 1 guessed `[5, 6]`, and 2 must respond | player 2 submits `Show 5` | The first sub turn is over, and the waiting guess is played at once: a new sub turn is open, and 3 must act |
| T12 | no sub turn is open, and player 1 must act | `runOutOfTime` | The waiting guess is played: a sub turn is open, and 3 must act |

**Time limits**

| # | Given | When | Then |
|---|---|---|---|
| L1 | only a limit of 30 for the main turn | `createTimeLimits(30)` | 30 for the main turn and 30 for a response |
| L2 | a limit of 30 for the main turn and 10 for a response | `createTimeLimits(30, 10)` | 30 and 10 |
| L3 | no limits | `createTimeLimits()` | `none` for both: no time limit |
| L4 | the limits of L2, and a match with no sub turn | `currentTimeLimit(match, timeLimits)` | 30, the one of the main turn |
| L5 | the limits of L2, and a match with an open sub turn | `currentTimeLimit(match, timeLimits)` | 10, the one of a response |

### 3.2 Invalid input

| # | Given | When | Then (error) |
|---|---|---|---|
| I1 | T1 | player 2 submits again | `InvalidActor`; the first move of player 2 is kept |
| I2 | the match | player 4, who is not in it, submits `a` | `InvalidActor`; 1, 2 and 3 must still act |
| I3 | the match | player 2 submits `bad`, and then `a` | `InvalidMove`, and player 2 must still act. Then `a` is accepted |
| I4 | player 3 is the `Winner`, so the match is over | player 1 submits `a` | `InvalidActor`: nobody must act |
| I5 | T6 | player 1 submits `a` | `InvalidActor`; 2 must still act |

### 3.3 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | I4, so nobody must act | `runOutOfTime`, and `playForAway` | `positionsToAct(turnType, match) is not empty` |

## 4. Pseudocode

```
record TurnType   = { name, positionsToAct, playMove, playLostTurn, nextTurn }
    # name: a text that is not empty. It stands for this turn type in a saved game
    # and four functions about the main turns. Each turn type gives its own
    # positionsToAct(match): the positions of the players who must act now
    # playMove(match, partition, position, move): the new match, after this move
    # playLostTurn(match, partition, outcome): the new match, when whoever must act does not play. outcome: OutOfTime | Away
    # nextTurn(match, partition): the new match, with whoever must act next
    #     It is the same match while the main turn waits for someone
record TimeLimits = { mainTurn, response }                         # none: no time limit

error InvalidActor(reason) is an InvalidMove

function positionsToAct(turnType, match):                          # empty only when the match is over
    if isMatchOver(match):
        return empty list
    if match.subTurn is not none:
        return [currentActor(match.subTurn)]
    return turnType.positionsToAct(match)

function submitMove(turnType, match, partition, position, move):    # position: who submits the move
    if position is not in positionsToAct(turnType, match):
        raise InvalidActor("this player does not have to act now")

    # an invalid move raises the error of its own module, and propagates: there is no new match
    if match.subTurn is none:
        afterMove = turnType.playMove(match, partition, position, move)
    else:
        afterMove = playSubTurnMove(match, partition, move)
    return continueMatch(turnType, afterMove, partition)

function runOutOfTime(turnType, match, partition):                 # the time of whoever must act has ended
    return playWithoutPlayer(turnType, match, partition, OutOfTime)

function playForAway(turnType, match, partition):                  # whoever must act is away
    return playWithoutPlayer(turnType, match, partition, Away)

function playWithoutPlayer(turnType, match, partition, outcome):   # outcome: of the main turn, if it is lost
    assert positionsToAct(turnType, match) is not empty            # precondition: somebody must act

    if match.subTurn is none:
        afterTurn = turnType.playLostTurn(match, partition, outcome)
    else:
        move = randomChainedMove(match.subTurn, partition, match.randomState)      # the engine acts for this player
        afterChoice = copy of match with randomState: move.randomState
        afterTurn = playSubTurnMove(afterChoice, partition, move.chosen)
    return continueMatch(turnType, afterTurn, partition)

function continueMatch(turnType, match, partition):                # after a move, or after a player did not play
    if isMatchOver(match) or match.subTurn is not none:
        return match                                               # nobody is next, or the main turn waits
    return turnType.nextTurn(match, partition)

function createTimeLimits(mainTurn = none, response = mainTurn):
    return TimeLimits { mainTurn, response }

function currentTimeLimit(match, timeLimits):                      # of whoever must act now
    if match.subTurn is none:
        return timeLimits.mainTurn
    return timeLimits.response
```

Notes:

- `InvalidMove` comes from `action`, `isMatchOver` comes from `match`, `playSubTurnMove` comes from `main-turn`, and `currentActor` and `randomChainedMove` come from `sub-turn`.
- This file never looks inside a move, as `action` never does. A new action or a new turn type needs no change here.
- Whoever runs a match uses five functions of this file: `positionsToAct`, `submitMove`, `runOutOfTime`, `playForAway` and `currentTimeLimit`.
