# Turn Flow: pseudocode

## 1. Responsibility

Decide whose turn it is, in order from position 1 to N, skip eliminated players, and end the match when a winner exists.

## 2. Domain rules

- A `Player` is `{ position, status }`. `position` is an integer from 1 to N with no gaps. `status` is `Active`, `Eliminated`, or `Winner`.
- Name and other player data are out of scope for now.
- A `Match` has at least 2 players (precondition).
- Turns go in order: position 1, then 2, ..., then N. There is no wrap-around. A cyclic main turn is future work.
- Only `Active` players take turns. `Eliminated` and `Winner` players are skipped.
- The outcome of an answer comes from `final-answer`: `resolveFinalAnswer` and `resolveLastRemaining`. This module applies the outcome to player statuses but does not decide it.
- The match does not own the sets of items. `playTurn` receives the `Partition` (see `item-collection`) and hands it to `final-answer`.
- Each player answers once. An eliminated player never answers again.
- A match always ends with exactly one `Winner`. A player who becomes the only `Active` player is made `Winner` at once, before any further turn, so no match ends with zero winners.
- A match has at most one `Winner` at any time. A correct answer ends the match at once; the last-remaining rule runs only after an elimination, never after a correct answer.
- Modules are client-agnostic. Every player's final answer is an input to `playTurn`, the same way for every position.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Game results (F):** the match state changes as the rules say.
- **Invalid input (I):** `InvalidFinalAnswer` propagates from `final-answer`, and nothing changes.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

### 3.1 Game results

| # | Given | When | Then |
|---|---|---|---|
| F1 | `startMatch(3)` | read the match | 3 players, all `Active`; current player is position 1 |
| F2 | match of 3 players, current is 1 | `playTurn` with a correct answer from position 1 | Position 1 is the only `Winner`; `isOver` is true |
| F3 | match of 3 players, current is 1 | `playTurn` with a wrong answer | Position 1 is `Eliminated`; current becomes position 2 |
| F4 | positions 1 eliminated, current is 2 | `advance` | Current becomes position 3 (order kept) |
| F5 | 3 players; the answers for positions 1 and 2 are wrong, position 2's comes from `pickRandomItems` with a fixed random source | `playTurn` twice | Position 3, the last `Active` player, is never asked to answer: it becomes `Winner` automatically after the second `playTurn`; the match is over with exactly one `Winner` |
| F6 | 2 players, position 1 wrong | `playTurn` | Position 1 `Eliminated`; position 2 is the only `Active` player and is `Winner` automatically |
| F7 | 2 players, current is 1 | `playTurn` with a correct answer | Position 1 is `Winner`; position 2 stays `Active`; exactly one `Winner` |
| F8 | 3 players, position 1 wrong, then position 2 correct | `playTurn` twice | Only position 2 is `Winner`; position 3 stays `Active`; exactly one `Winner` |

### 3.2 Invalid input

| # | Given | When | Then (error) |
|---|---|---|---|
| I1 | match of 3 players, current is 1 | `playTurn` with an empty answer, a duplicate, an item not in the global set, or a wrong-size answer | `InvalidFinalAnswer` propagates; no player status changes; current player is still 1 |

### 3.3 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | `startMatch(1)` | start the match | `playerCount >= 2` |
| P2 | any match where `isOver` is true | `playTurn` | `isOver(match) is false` |

## 4. Pseudocode

```
record Player = { position, status }        # status: Active | Eliminated | Winner
record Match  = { players, currentPosition }

function startMatch(playerCount):
    assert playerCount >= 2
    players = empty list
    for position from 1 to playerCount:
        append Player { position: position, status: Active } to players
    return Match { players: players, currentPosition: 1 }

function currentPlayer(match):
    return the player in match.players at match.currentPosition

function advance(match):
    for each player after currentPosition in position order:
        if player.status is Active:
            match.currentPosition = player.position
            return match
    match.currentPosition = none                 # no next Active player; no wrap-around
    return match

function isOver(match):
    # a match is over exactly when its one Winner exists
    return any player has status Winner

function playTurn(match, partition, finalAnswer):
    assert isOver(match) is false
    player = currentPlayer(match)

    # InvalidFinalAnswer, if raised here, propagates before any status changes
    outcome = resolveFinalAnswer(partition, finalAnswer)
    if outcome is Won:
        player.status = Winner
        return match                     # match over; no automatic win for anyone else

    player.status = Eliminated
    remaining = count of players with status Active  # never 0, and no Winner exists here
    if resolveLastRemaining(remaining) is Won:
        set the one Active player's status to Winner

    return advance(match)
```

Notes:

- `playTurn` takes `finalAnswer` as an input for whichever player is current. Opponents at positions 2 to N get their answers from `pickRandomItems(partition.globalItemSet, size of the Final Answer Set, randomInteger)` in the `randomness` module, passed in by the caller.
- `advance` never moves backwards. Once the current player is past N, there is no current player.
- The match-over check is the only place that ends the match.
