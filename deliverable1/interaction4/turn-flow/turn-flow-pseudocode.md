# Turn Flow: pseudocode

## 1. Responsibility

Decide whose turn it is, in order from position 1 to N, skip eliminated players, and end the match when a winner exists or no player can act.

## 2. Domain rules

- A `Player` is `{ position, status }`. `position` is an integer from 1 to N with no gaps. `status` is `Active`, `Eliminated`, or `Winner`.
- Name and other player data are out of scope for this interaction.
- A `Match` has at least 2 players (precondition).
- Turns go in order: position 1, then 2, ..., then N. There is no wrap-around. A cyclic main turn is future work.
- Only `Active` players take turns. `Eliminated` and `Winner` players are skipped.
- The outcome of an answer comes from `final-answer`: `resolveFinalAnswer` and `resolveLastRemaining`. This module applies the outcome to player statuses but does not decide it.
- Each player answers once. An eliminated player never answers again.
- Modules are client-agnostic. Every player's final answer is an input to `playTurn`, the same way for every position.

## 3. Test cases

Written before the behavior. Each case is given / when / then.

| # | Given | When | Then |
|---|---|---|---|
| F1 | `startMatch(3)` | read the match | 3 players, all `Active`; current player is position 1 |
| F2 | `startMatch(1)` | start the match | Invalid: at least 2 players are needed |
| F3 | match of 3 players, current is 1 | `playTurn` with a correct answer from position 1 | Position 1 is `Winner`; `isOver` is true |
| F4 | match of 3 players, current is 1 | `playTurn` with a wrong answer | Position 1 is `Eliminated`; current becomes position 2 |
| F5 | positions 1 eliminated, current is 2 | `advance` | Current becomes position 3 (order kept) |
| F6 | current is position 3 (last), wrong answer, others eliminated | `playTurn` | Only position 3 is left `Active`: it is `Winner` automatically; `isOver` is true |
| F7 | current is position N, wrong answer | `playTurn` | Player N is `Eliminated`; `advance` finds no later player, so the match is over (the user confirmed that position N is reached only when it is the last possible turn) |
| F8 | 2 players, position 1 wrong | `playTurn` | Position 1 `Eliminated`; position 2 is the only `Active` player and is `Winner` automatically |
| F9 | 3 players, position 1 wrong, position 2 wrong | `playTurn` twice | Position 3 is `Winner` automatically after the second `playTurn` |
| F10 | 3 players, `pickRandomItems` used for positions 2 and 3, fixed random source | scenario: position 1 wrong, position 2 wrong, position 3 wins automatically | Same result as F9; opponent answers are the random picks from `randomness` |
| F11 | any match where `isOver` is true | `playTurn` | Invalid: the match is already over |
| F12 | match of 3 players, current is 1 | `playTurn` with an empty answer or an answer with a duplicate | Raises `InvalidFinalAnswer`; no player status changes; current player is still 1 |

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
    if any player has status Winner:
        return true
    if no player has status Active:
        return true
    return false

function playTurn(match, correctCollection, finalAnswer):
    assert isOver(match) is false
    player = currentPlayer(match)

    # InvalidFinalAnswer, if raised here, propagates before any status changes
    outcome = resolveFinalAnswer(correctCollection, finalAnswer)
    if outcome is Won:
        player.status = Winner
    else:
        player.status = Eliminated

    remaining = count of players with status Active
    if resolveLastRemaining(remaining) is Won:
        set the one Active player's status to Winner

    return advance(match)
```

Notes:

- `playTurn` takes `finalAnswer` as an input for whichever player is current. Opponents at positions 2 to N get their answers from `pickRandomItems(globalItemSet, size(correctCollection), randomInteger)` in the `randomness` module, passed in by the caller.
- `advance` never moves backwards. Once the current player is past N, there is no current player.
- The match-over check is the only place that ends the match.
