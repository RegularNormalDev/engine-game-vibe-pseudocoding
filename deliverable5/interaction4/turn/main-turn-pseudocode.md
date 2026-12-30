# Main Turn: pseudocode

## 1. Responsibility

Play one main action of any kind: check its move, wait for its sub turn if it has one, and apply its outcome to the match.

## 2. Domain rules

### A main turn

- A main turn is always for a main action (see `action`). The player picks one of those available to them.
- The main actions come with the match (see `match`). Today all of them are always available. If a later condition disables one, the main turn stays the same.
- This module does not know any action by name. Each kind of action says how its move is checked, what it leads to, and what it does to the status of its player. So a new main action needs no change here.
- It is played by the player at `currentPosition`. The turn type puts that player there (see `sequential-main-turn`).
- A main action does the same to the match in every turn type. So this module does not decide who must act, when a move is resolved, or who is next.
- If a player's time runs out, or if they are away, they lose that turn and nothing else happens to them. It is kept as a finished turn with no action, and its outcome says why: `OutOfTime` or `Away` (see `turn`).
- An invalid choice raises an error and changes nothing, so the same player still has to choose.
- Every move gives a new match, and the match that was passed in stays as it was.
- When the engine acts for an eliminated player, it uses the random state of the match, and the new match has the next one (see `randomness`).

### With a sub turn, or without one

- If the action requires a chained action from the others, a sub turn starts (see `sub-turn`). The main turn waits: no main action is possible until the sub turn is over.
- The order in which the others act is received with the move. The turn type gives it.
- If the action requires nothing, the main turn is finished at once.

### The outcome

- When the action is done, and its sub turn too if it has one, its kind gives the outcome. The finished turn is kept with it.
- The outcome can change the status of the player who did the action: `Winner`, `Eliminated`, or still `Active`. It changes nobody else's.
- After an elimination, a player who is the only `Active` one left is made `Winner` at once (see `match`).
- That is all a main action can do to a match today. One that changes something else, such as who holds an item, would need a new rule first.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (M, L, U):** the returned match is as the rules say, and the match that was passed in stays as it was.
- **Invalid input (I):** an error is raised, and nothing changes.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

The kinds used here are made up, so no case depends on a real action. The real ones have their own cases, in a match, in `guess` and `final-answer`.

| Main action | Requires | Its moves | Its outcome | The status after it |
|---|---|---|---|---|
| `Declare` | nothing | `win`, `lose` and `stay` | the same word | `Winner`, `Eliminated` and `Active` |
| `Ask` | `Reply` | only `m` | the moves of the others, in order | `Active` |
| `Dare` | `Reply` | only `m` | `win` if someone submitted `end`, and `lose` if not | `Winner` or `Eliminated` |

`Reply` is the chained action of `sub-turn`: its moves are `a`, `b` and `end`, and `end` ends the sub turn. Any other move, of any of them, raises `InvalidMove`.

The match has these three main actions, 3 players, and it is position 1's turn, unless stated otherwise. "Does `Declare` with `win`" means `playMainAction` with that `ChosenAction`, and "submits" means `playSubTurnMove`. The others act in the order 2, 3, unless stated otherwise.

When a case has several moves, each one is played on the match that the one before returned. No case goes on to the next main turn, because this module does not decide who is next: `currentPosition` never changes.

### 3.1 Without a sub turn

| # | Given | When | Then |
|---|---|---|---|
| M1 | a new match | position 1 does `Declare` with `stay` | The turn is finished, and kept with its action, move and outcome. Everyone is still `Active` |
| M2 | a new match | position 1 does `Declare` with `win` | Position 1 is the only `Winner`, and the match is over. The others stay `Active` |
| M3 | a new match | position 1 does `Declare` with `lose` | Position 1 is `Eliminated`, and the match is not over |
| M4 | 2 players | position 1 does `Declare` with `lose` | Position 1 is `Eliminated`, and position 2 is the `Winner` at once |
| M5 | position 1 is `Eliminated`, and it is position 2's turn | position 2 does `Declare` with `lose` | Position 3, the last `Active` player, is the `Winner` at once. Only the turn of position 2 is kept |

### 3.2 With a sub turn

| # | Given | When | Then |
|---|---|---|---|
| M6 | a new match | position 1 does `Ask` with `m` | A sub turn starts and position 2 must act. No turn is finished yet |
| M7 | M6 | 2 submits `a`, and 3 submits `b` | The sub turn is over. The turn is kept, and its outcome has both moves. Everyone is still `Active` |
| M8 | M6 | 2 submits `end` | The sub turn is over, and 3 is not asked |
| M9 | the order received is 3, 2 | position 1 does `Ask` with `m` | 3 must act first: the order is the one received |
| M10 | position 2 is `Eliminated`; `AlwaysLowest` | position 1 does `Ask` with `m` | The engine submits `a` for 2, and 3 must act |
| M11 | position 3 is `Eliminated`; `AlwaysLowest` | position 1 does `Ask` with `m`, and 2 submits `b` | The engine submits `a` for 3, so the sub turn is over |
| M12 | a new match | position 1 does `Dare` with `m`, and 2 and 3 submit `a` | Position 1 is `Eliminated`, but only when the sub turn is over. An action can have a sub turn and also change a status |
| M13 | a new match | position 1 does `Dare` with `m`, and 2 submits `end` | Position 1 is the `Winner` |
| M14 | position 2 is `Eliminated`; the seed 5 | position 1 does `Ask` with `m`, twice on this same match | The same new match, both times. It has the next random state, because the engine chose a move for 2 |
| M15 | a new match with the seed 5 | position 1 does `Ask` with `m`, 2 submits `a`, and 3 submits `b` | The random state is still the first one, with the counter at 0: the players chose every move themselves |

### 3.3 A lost main turn

| # | Given | When | Then |
|---|---|---|---|
| L1 | a new match | `loseMainTurn` with `OutOfTime` | The turn of position 1 is kept, with no action, no move and the outcome `OutOfTime`. Everyone is still `Active` |
| L2 | a new match | `loseMainTurn` with `Away` | The same, with the outcome `Away` |

### 3.4 The match passed in stays as it was

`Then` says what the returned match is. In every case, the match passed in is also compared with how it was before the call: nothing in it is different.

| # | Given | When | Then (the returned match) |
|---|---|---|---|
| U1 | a new match | `playMainAction` with `Declare` and `lose` | Position 1 is `Eliminated`, and one turn is kept |
| U2 | a new match | `playMainAction` with `Ask` and `m` | A sub turn is open |
| U3 | M6 | `playSubTurnMove` with `a` | 3 must act. In the match passed in, 2 must still act |
| U4 | position 2 is `Eliminated`, and the sub turn of `Ask` has just started; `AlwaysLowest` | `continueMainTurn` | 3 must act. In the match passed in, the sub turn has no moves |
| U5 | a new match | `playMainAction` twice on this same match: with `Ask`, and with `Declare` and `win` | Two different matches: in one, 2 must act. In the other, position 1 is the `Winner`. A move can be tried without spoiling the match |
| U6 | a new match | `loseMainTurn` with `OutOfTime` | One turn is kept |

### 3.5 Invalid input

| # | Given | When | Then (error) |
|---|---|---|---|
| I1 | a new match | position 1 does `Declare` with `x` | `InvalidMove`; no status changes, and no turn is kept |
| I2 | a new match | position 1 does `Ask` with `x` | `InvalidMove`; no sub turn starts |
| I3 | M6 | 2 submits `c` | `InvalidMove`; 2 must still act |
| I4 | a new match | position 1 picks `Reply`, a chained action | `InvalidMainAction` (this main action is not available) |
| I5 | a match that started with only `Declare` | position 1 picks `Ask` | `InvalidMainAction` (this main action is not available) |

### 3.6 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | M2, so the match is over | position 1 does any main action | `isMatchOver(match) is false` |
| P2 | M6, so 2 must act | position 1 does any main action | `match.subTurn is none`: the main turn waits |
| P3 | a new match | `playSubTurnMove` | `match.subTurn is not none` |
| P4 | M2, so the match is over | `loseMainTurn` | `isMatchOver(match) is false` |
| P5 | M6, so 2 must act | `loseMainTurn` | `match.subTurn is none`: position 2 must act, and not position 1 |

## 4. Pseudocode

```
record ChosenAction = { kind, move }             # the main action a player picks on their turn, and its move

error InvalidMainAction(reason) is an InvalidMove

function playMainAction(match, partition, chosen, positions):
    # chosen: the ChosenAction of the current player
    # positions: every player, in the order in which they act if the action requires it
    assert isMatchOver(match) is false
    assert match.subTurn is none                 # the main turn waits until its sub turn is over
    if chosen.kind is not in availableMainActions(match):
        raise InvalidMainAction("this main action is not available")

    player = currentPlayer(match)
    action = startMainAction(chosen.kind, player.position, player.status is Eliminated)

    # an invalid move raises the error of its own module, and propagates: there is no new match
    move = action.kind.acceptMainMove(partition, chosen.move)

    required = requiredActions(action, positions)
    if required is empty:
        return finishMainTurn(match, partition, action, move, empty list, empty list)
    subTurn = startSubTurn(action, move, required)
    return continueMainTurn(copy of match with subTurn: subTurn, partition)

function loseMainTurn(match, outcome):           # the current player does not play. outcome: OutOfTime | Away
    assert isMatchOver(match) is false
    assert match.subTurn is none                 # in a sub turn, its current actor must act
    return matchWithPlayedTurn(match, none, none, outcome)
```

### While its sub turn is open

```
function playSubTurnMove(match, partition, move):       # move: of the player who must act in the sub turn
    assert match.subTurn is not none

    # an invalid move propagates: there is no new match
    subTurn = playChainedAction(match.subTurn, partition, move)

    return continueMainTurn(copy of match with subTurn: subTurn, partition)

function continueMainTurn(match, partition):            # when a sub turn starts, and after each move in it
    eliminated = position of every player in match.players with status Eliminated
    played = playForEliminated(match.subTurn, partition, eliminated, match.randomState)
    subTurn = played.chosen
    if isSubTurnOver(subTurn) is false:
        return copy of match with subTurn: subTurn, randomState: played.randomState    # wait for the next player's own move

    closed = copy of match with subTurn: none, randomState: played.randomState
    return finishMainTurn(closed, partition, subTurn.mainAction, subTurn.mainMove, subTurn.required, subTurn.moves)
```

### When it is finished

```
function finishMainTurn(match, partition, action, move, required, moves):    # required, moves: empty without a sub turn
    outcome = action.kind.outcomeOf(partition, action, move, required, moves)
    afterTurn = matchWithPlayedTurn(match, action, move, outcome)
    return applyStatus(afterTurn, action.kind.statusAfter(outcome))

function applyStatus(match, status):             # status: of the current player, after their main action
    afterStatus = matchWithStatus(match, match.currentPosition, status)
    if status is not Eliminated:
        return afterStatus                       # nobody else wins

    activePlayers = every player in afterStatus.players with status Active    # never empty, and no Winner exists here
    if outcomeForRemainingPlayers(size(activePlayers)) is Won:
        lastPlayer = the only one of activePlayers
        return matchWithStatus(afterStatus, lastPlayer.position, Winner)      # match over: that player does not need to act
    return afterStatus
```

Notes:

- `availableMainActions`, `isMatchOver`, `currentPlayer`, `matchWithStatus`, `matchWithPlayedTurn` and `outcomeForRemainingPlayers` come from `match`. `startMainAction`, `requiredActions` and `InvalidMove` come from `action`.
- `acceptMainMove`, `outcomeOf` and `statusAfter` belong to the kind of the action (see `action`). They are the only way in which this module learns about a guess, a Final Answer or any other main action.
- `startSubTurn`, `playChainedAction`, `playForEliminated` and `isSubTurnOver` come from `sub-turn`. It plays the chained actions, and this module closes the sub turn and keeps the finished main turn.
- Whoever runs a match does not call this module. It uses `turn`, which checks who can act and says who is next.
- `loseMainTurn` does not start an action, because the player did nothing.
