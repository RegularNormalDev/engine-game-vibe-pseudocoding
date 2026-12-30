# Sub Turn: pseudocode

## 1. Responsibility

Let the other players do a chained action, one at a time, and end when a move ends it or after the last player.

## 2. Domain rules

- A sub turn starts when a main action requires a chained action from the other players (see `action`). The main turn waits until it is over (see `main-turn`).
- It is the same for every chained action. Today the guessing response is the only one, so the only sub turn is the Guessing Response Round: the responses to one guess.
- A sub turn is always sequential, in every turn type: one player at a time must act. Not going first is an advantage, because a player who is asked later may not have to do anything.
- It receives who must act, in order. It does not decide that order (see `sequential-main-turn`).
- The player whose main action started it does not act. Each of the others acts at most once.
- Each chained action says which moves are allowed, checks them, and says which ones end the sub turn early. For a guessing response, that is a `Show` (see `guessing-response`).
- When a move ends the sub turn, the players after it are not asked. Otherwise it ends after the last player.
- For an eliminated player, the engine submits one allowed move at once, picked at random. It does the same when the time of a player runs out (see `turn`).
- For those moves it receives the random state, and it returns the next one, as a `RandomChoice` (see `randomness`). A sub turn does not keep it: the match does.
- A sub turn only collects the moves. The module of the main action gives the outcome from them. For a guess, that is `guess`.
- A sub turn has no winner and no loser, and eliminates no one.
- Every move gives a new sub turn, and the one that was passed in stays as it was.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (G, A, R, E, U):** the sub turn goes on or ends as the rules say, and the one that was passed in stays as it was.
- **Invalid input (I):** the error of the chained action propagates, and nothing changes.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

The kinds used here are made up, so no case depends on a real action. `Ask` is a main action that requires `Reply`, and these are the three functions of `Reply`:

- `allowedMoves`: `[a, b, end]`, except for position 4, who can only submit `a`.
- `acceptChainedMove`: raises `InvalidMove` for a move that is not allowed.
- `endsSubTurn`: true only for `end`.

There are 4 players. Position 1 did `Ask` with the move `m`, and the others must act in the order 2, 3 and 4, unless stated otherwise. "Submits" means `playChainedAction`. When a case has several moves, each one is played on the sub turn that the one before returned.

### 3.1 Results

**How it goes**

| # | Given | When | Then |
|---|---|---|---|
| G1 | the action `Ask` and its required actions | `startSubTurn` | 2, 3 and 4 must act, in that order. 2 is first, and the sub turn is not over |
| G2 | a new sub turn | 2 submits `end` | It is over. 3 and 4 are not asked |
| G3 | a new sub turn | 2 submits `a` | It is not over, and 3 must act |
| G4 | a new sub turn | 2 submits `b`, and 3 submits `end` | It is over, with the moves of 2 and 3, in that order. 4 is not asked |
| G5 | a new sub turn | 2, 3 and 4 submit `a` | It is over: everyone has acted |
| G6 | the order is 4, 2 and 3 | `startSubTurn` | 4 is first, and then 2 and 3: the order is always the one received |
| G7 | 2 players, the smallest match | position 2 submits `a` | It is over: only position 2 had to act |

**The allowed moves**

`When` is always `allowedChainedMoves(subTurn, partition)`.

| # | Given | Then |
|---|---|---|
| A1 | a new sub turn | `a`, `b` and `end`: the ones of position 2, who must act |
| A2 | 2 and 3 submitted `a` | Only `a`: the only allowed move of position 4 |

**A random move**

`When` is always `randomChainedMove(subTurn, partition, randomState)`.

| # | Given | Then |
|---|---|---|
| R1 | a new sub turn; `AlwaysLowest`, then `AlwaysHighest` | `a`, then `end`. The sub turn does not change, because nobody has acted yet |
| R2 | 2 and 3 submitted `a`; `AlwaysHighest` | `a`: the only allowed move of position 4 |

**Eliminated players**

`When` is always `playForEliminated(subTurn, partition, eliminated, randomState)`.

| # | Given | Then |
|---|---|---|
| E1 | 2 is eliminated; `AlwaysLowest` | The engine submits `a` for 2, and 3 must act |
| E2 | 2 is eliminated; `AlwaysHighest` | The engine submits `end` for 2, so the sub turn is over. 3 and 4 are not asked |
| E3 | 2, 3 and 4 are eliminated; `AlwaysLowest` | The sub turn is over, with three moves |
| E4 | only 3 is eliminated, and 2 must act | The same sub turn, and the same random state: it waits for 2 |
| E5 | 3 is eliminated, and 2 has submitted `a`; `AlwaysLowest` | The engine submits `a` for 3, and 4 must act |
| E6 | nobody is eliminated | The same sub turn, and the same random state |
| E7 | 2 and 3 are eliminated; the seed 2 | The engine submits `b` for 2 and `a` for 3. The second move uses the random state that the first one returned. The sub turn waits for 4 |

**The sub turn passed in stays as it was**

| # | Given | When | Then |
|---|---|---|---|
| U1 | a new sub turn | 2 submits `a` | In the returned one, 3 must act. In the one passed in, there is no move and 2 must still act |
| U2 | 2 is eliminated; `AlwaysLowest` | `playForEliminated` | The same: in the one passed in, there is no move and 2 must still act |

### 3.2 Invalid input

| # | Given | When | Then (error) |
|---|---|---|---|
| I1 | a new sub turn | 2 submits `c` | `InvalidMove`; no move is kept, and 2 must still act |

### 3.3 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | G2, so a move ended it | 3 submits `a` | `isSubTurnOver(subTurn) is false` |
| P2 | G5, so everyone has acted | someone submits `a` | `isSubTurnOver(subTurn) is false` |
| P3 | no required actions | `startSubTurn` | `required is not empty`: there is nobody to act |
| P4 | G2, so the sub turn is over | `allowedChainedMoves` | `isSubTurnOver(subTurn) is false`: nobody has to act |

## 4. Pseudocode

```
record SubTurn = { mainAction, mainMove, required, moves }
    # mainAction, mainMove: the action that requires the others, and its move. Today, a guess and its items
    # required: a chained Action for each player who may have to act, in order
    # moves: a PlayerMove for each player who has acted, in the same order

function startSubTurn(mainAction, mainMove, required):
    assert required is not empty                       # precondition: somebody has to act
    return SubTurn { mainAction, mainMove: copy of mainMove, required, moves: empty list }

function isSubTurnOver(subTurn):
    if subTurn.moves is empty:
        return false
    last = the last of subTurn.moves
    chainedKind = subTurn.mainAction.kind.requires
    return chainedKind.endsSubTurn(last.move) or size(subTurn.moves) is equal to size(subTurn.required)

function currentAction(subTurn):                       # the chained action that has to be done now
    assert isSubTurnOver(subTurn) is false
    return subTurn.required[size(subTurn.moves)]

function currentActor(subTurn):                        # the position of the player who must act now
    return actorPosition of currentAction(subTurn)

function playChainedAction(subTurn, partition, move):  # move: of the current actor
    action = currentAction(subTurn)

    # an invalid move raises the error of its own module, and propagates: there is no new sub turn
    accepted = action.kind.acceptChainedMove(partition, action.actorPosition, subTurn.mainMove, move)

    done = PlayerMove { position: action.actorPosition, move: accepted }
    return copy of subTurn with moves: subTurn.moves followed by [done]

function allowedChainedMoves(subTurn, partition):      # what the current actor can submit
    action = currentAction(subTurn)
    return action.kind.allowedMoves(partition, action.actorPosition, subTurn.mainMove)

function randomChainedMove(subTurn, partition, randomState):    # a RandomChoice of one allowed move of the current actor
    return automaticMove(allowedChainedMoves(subTurn, partition), randomState)

function playForEliminated(subTurn, partition, eliminated, randomState):    # eliminated: the positions of those players
    # a RandomChoice of the sub turn, after the moves that the engine chose
    current = RandomChoice { chosen: subTurn, randomState }
    while isSubTurnOver(current.chosen) is false:
        if moveSubmitter(currentActor(current.chosen) is in eliminated) is Actor:
            return current                             # wait for this player's own move
        move = randomChainedMove(current.chosen, partition, current.randomState)
        nextSubTurn = playChainedAction(current.chosen, partition, move.chosen)
        current = RandomChoice { chosen: nextSubTurn, randomState: move.randomState }
    return current
```

Notes:

- `RandomChoice` comes from `randomness`. `PlayerMove`, `automaticMove` and `moveSubmitter` come from `action`. `allowedMoves`, `acceptChainedMove` and `endsSubTurn` belong to the kind of the chained action.
- `required` comes from `requiredActions` of `action`, which leaves out the player who did the main action. So who must act is decided in one place.
- `randomChainedMove` only gives a move for a player who does not choose. The engine uses it for players who are eliminated or away, and for players whose time ran out, and `bot` uses it for the bots.
- A sub turn never shows a move to anyone. The module of the main action decides who may see what, and `match` shows the allowed moves only to the player who must act.
