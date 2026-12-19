# Turn Flow: pseudocode

## 1. Responsibility

Decide whose turn it is, in order from position 1 to N. In a match, skip eliminated players and end it when a winner exists. In a guessing response round, pass the turn on each skip and end it at the first shown item or after the last player.

## 2. Domain rules

Sections 2 to 4 are the final-answer match. The guessing response round is in section 5.

- A `Player` is `{ position, status }`. `position` is an integer from 1 to N with no gaps. `status` is `Active`, `Eliminated`, or `Winner`.
- Name and other player data are out of scope for now.
- A `TurnOrder` has at least 2 players (precondition). Both flows use it; a final-answer match is a `TurnOrder` with the rules below.
- Turns go in order: position 1, then 2, ..., then N. There is no wrap-around. A cyclic main turn is future work.
- Only `Active` players take turns. `Eliminated` and `Winner` players are skipped.
- The outcome of an answer comes from `final-answer`: `outcomeOfFinalAnswer` and `outcomeForRemainingPlayers`. This module applies the outcome to player statuses but does not decide it.
- The match does not own the sets of items. `playFinalAnswerTurn` receives the `Partition` (see `item-collection`) and hands it to `final-answer`.
- Each player answers once. An eliminated player never answers again.
- A match always ends with exactly one `Winner`. A player who becomes the only `Active` player is made `Winner` at once, before any further turn, so no match ends with zero winners.
- A match has at most one `Winner` at any time. A correct answer ends the match at once; the last-remaining rule runs only after an elimination, never after a correct answer.
- Modules are client-agnostic. Every player's final answer is an input to `playFinalAnswerTurn`, the same way for every position.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Game results (F):** the match state changes as the rules say.
- **Invalid input (I):** `InvalidFinalAnswer` propagates from `final-answer`, and nothing changes.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

### 3.1 Game results

| # | Given | When | Then |
|---|---|---|---|
| F1 | `startFinalAnswerMatch(3)` | read the match | 3 players, all `Active`; current player is position 1 |
| F2 | match of 3 players, current is 1 | `playFinalAnswerTurn` with a correct answer from position 1 | Position 1 is the only `Winner`; `isFinalAnswerMatchOver` is true |
| F3 | match of 3 players, current is 1 | `playFinalAnswerTurn` with a wrong answer | Position 1 is `Eliminated`; current becomes position 2 |
| F4 | positions 1 eliminated, current is 2 | `advanceTurn` | Current becomes position 3 (order kept) |
| F5 | 3 players; the answers for positions 1 and 2 are wrong, position 2's comes from `pickRandomItems` with a fixed random source | `playFinalAnswerTurn` twice | Position 3, the last `Active` player, is never asked to answer: it becomes `Winner` automatically after the second `playFinalAnswerTurn`; the match is over with exactly one `Winner` |
| F6 | 2 players, position 1 wrong | `playFinalAnswerTurn` | Position 1 `Eliminated`; position 2 is the only `Active` player and is `Winner` automatically |
| F7 | 2 players, current is 1 | `playFinalAnswerTurn` with a correct answer | Position 1 is `Winner`; position 2 stays `Active`; exactly one `Winner` |
| F8 | 3 players, position 1 wrong, then position 2 correct | `playFinalAnswerTurn` twice | Only position 2 is `Winner`; position 3 stays `Active`; exactly one `Winner` |

### 3.2 Invalid input

| # | Given | When | Then (error) |
|---|---|---|---|
| I1 | match of 3 players, current is 1 | `playFinalAnswerTurn` with an empty answer, a duplicate, an item not in the global set, or a wrong-size answer | `InvalidFinalAnswer` propagates; no player status changes; current player is still 1 |

### 3.3 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | `startFinalAnswerMatch(1)` | start the match | `playerCount >= 2` |
| P2 | any match where `isFinalAnswerMatchOver` is true | `playFinalAnswerTurn` | `isFinalAnswerMatchOver(match) is false` |

## 4. Pseudocode

```
record Player = { position, status }        # status: Active | Eliminated | Winner
record TurnOrder = { players, currentPosition }

function startTurnOrder(playerCount):                # shared by both flows
    assert playerCount >= 2
    players = empty list
    for position from 1 to playerCount:
        append Player { position: position, status: Active } to players
    return TurnOrder { players: players, currentPosition: 1 }

function startFinalAnswerMatch(playerCount):
    return startTurnOrder(playerCount)

function currentPlayer(turns):
    return the player in turns.players at turns.currentPosition

function advanceTurn(turns):
    for each player in turns.players after turns.currentPosition in position order:
        if player.status is Active:
            turns.currentPosition = player.position
            return turns
    turns.currentPosition = none                 # no next Active player; no wrap-around
    return turns

function isFinalAnswerMatchOver(match):
    # a match is over exactly when its one Winner exists
    return any player in match.players has status Winner

function playFinalAnswerTurn(match, partition, finalAnswer):
    assert isFinalAnswerMatchOver(match) is false
    player = currentPlayer(match)

    # InvalidFinalAnswer, if raised here, propagates before any status changes
    outcome = outcomeOfFinalAnswer(partition, finalAnswer)
    if outcome is Won:
        player.status = Winner
        return match                     # match over; no automatic win for anyone else

    player.status = Eliminated
    remainingPlayerCount = count of players with status Active  # never 0, and no Winner exists here
    if outcomeForRemainingPlayers(remainingPlayerCount) is Won:
        set the one Active player's status to Winner

    return advanceTurn(match)
```

Notes:

- `playFinalAnswerTurn` takes `finalAnswer` as an input for whichever player is current. Opponents at positions 2 to N get their answers from `pickRandomItems(partition.globalItemSet, size of the Final Answer Set, randomInteger)` in the `randomness` module, passed in by the caller.
- `advanceTurn` never moves backwards. Once the current player is past N, there is no current player.
- The match-over check is the only place that ends the match.

## 5. Guessing response round

This exists to play with `guessing-response` in turns. It may be refactored or removed later.

### Domain rules

- A `GuessingResponseRound` starts from a guess that is given to it. No player owns or makes the guess yet; for testing, `config` will generate it.
- Players respond in position order, 1 to N, with no wrap-around. Each responds at most once.
- `guessing-response` decides which responses are allowed. This module only passes the turn on.
- A `Skip` passes the turn to the next player.
- The first `Show` ends the round. Later players are not asked, even if they hold a guessed item.
- If player N skips, the round ends with nothing shown.
- A round has no winner and no loser. No player is eliminated, so every player is asked unless an earlier one shows.
- A round is isolated from the final-answer match. Neither changes the other.

### Test cases (given / when / then)

Same three kinds as section 3. In all cases the partition `P` has global set `[1, 2, ..., 8]`, Final Answer Set `[1, 2]`, and Player Sets `[3]` (position 1), `[4, 5]` (position 2) and `[6]` (position 3). The round has 3 players unless stated otherwise.

**Results**

| # | Given (guess) | When | Then |
|---|---|---|---|
| G1 | `[3, 7]` | `startGuessingResponseRound(3, guess)` | Current player is position 1; round is not over; nothing shown |
| G2 | `[3, 4]` | position 1 responds `Show 3` | Round is over; shown `3` by position 1; position 2 is not asked, although it holds `4` |
| G3 | `[4, 7]` | position 1 responds `Skip` | Current player is position 2; round is not over |
| G4 | `[4, 5]` | `Skip`, then `Show 5` | Round is over; shown `5` by position 2 |
| G5 | `[6]` | `Skip`, `Skip`, then `Show 6` | Round is over; shown `6` by position 3 (the last player) |
| G6 | `[7, 8]` | `Skip` three times | Round is over; nothing shown |
| G7 | `[6]` | the round is played to its end | All players are still `Active`; there is no `Winner` |
| G8 | a match where position 1 is `Eliminated`, and a new round | the round starts | Position 1 is asked first; the match is unchanged |

**Invalid input**

| # | Given (guess) | When | Then (error) |
|---|---|---|---|
| I2 | `[3, 7]` | position 1 responds `Skip` | `InvalidResponse`; current player is still 1; nothing shown |
| I3 | `[4, 7]` | position 1 responds `Show 4` | `InvalidResponse`; current player is still 1; nothing shown |
| I4 | `[99]` | position 1 responds `Skip` | `InvalidGuess`; current player is still 1; nothing shown |

**Precondition failures**

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P3 | `startGuessingResponseRound(1, [3])` | start the round | `playerCount >= 2` (from `startTurnOrder`) |
| P4 | a round where an item was shown | `playGuessingResponseTurn` | `isGuessingResponseRoundOver(round) is false` |
| P5 | a round where every player skipped | `playGuessingResponseTurn` | `isGuessingResponseRoundOver(round) is false` |
| P6 | guess `[7]`, a round of 4 players, positions 1 to 3 skipped | `playGuessingResponseTurn` | position 4 has no Player Set (from `guessing-response`) |

### Pseudocode

```
record GuessingResponseRound = { turns, guess, shownBy, shownItem }

function startGuessingResponseRound(playerCount, guess):
    return GuessingResponseRound {
        turns: startTurnOrder(playerCount),
        guess: copy of guess,
        shownBy: none,
        shownItem: none
    }

function isGuessingResponseRoundOver(round):
    return round.shownBy is not none or round.turns.currentPosition is none

function playGuessingResponseTurn(round, partition, response):
    assert isGuessingResponseRoundOver(round) is false
    position = currentPlayer(round.turns).position

    # InvalidGuess or InvalidResponse, if raised here, propagates before anything changes
    accepted = acceptResponse(partition, position, round.guess, response)

    if accepted.type is Show:
        round.shownBy = position
        round.shownItem = accepted.item
    else:
        advanceTurn(round.turns)

    return round
```

Notes:

- A round keeps its own `TurnOrder` and never calls `playFinalAnswerTurn` on it, so every player stays `Active` and `advanceTurn` visits each position once.
- The response is an input, as the final answer is to `playFinalAnswerTurn`.
- An invalid guess is found at the first response, by `guessing-response`.
