# Turn Flow: pseudocode

## 1. Responsibility

Decide whose turn it is. In a match, go in order from position 1 to N, skip eliminated players and end it when a winner exists. In a guessing response round, start with the player after the guesser, go around once, pass the turn on each skip, and end it at the first shown item or after the last player.

## 2. Domain rules

Sections 2 to 4 are the final-answer match. The guessing response round is in section 5.

- A `Player` is `{ position, status }`. `position` is an integer from 1 to N with no gaps. `status` is `Active`, `Eliminated`, or `Winner`.
- Name and other player data are out of scope for now.
- A `TurnOrder` has at least 2 players (precondition). A final-answer match is a `TurnOrder` with the rules below. A guessing response round has its own order.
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

function startTurnOrder(playerCount):                # the order of the main turns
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

This is the sub turn of one guess (see `action`): the other players respond to it, one at a time, while the main turn waits.

### Domain rules

- A `GuessingResponseRound` starts when a player guesses. That player is the guesser.
- `guess` checks the guess and says which responses it requires. An invalid guess raises `InvalidGuess`, so the round does not start and nobody is asked.
- The player after the guesser responds first, then the next ones, going around once. With 3 players, if player 1 guesses, the order is 2, 3. If player 2 guesses, it is 3, 1.
- The guesser does not respond. Every other player does, eliminated ones included, and each responds at most once.
- `guessing-response` decides which responses are allowed. This module only passes the turn on.
- A `Skip` passes the turn to the next player.
- The first `Show` ends the round. Later players are not asked, even if they hold a guessed item.
- If the last player skips, the round ends with nothing shown.
- The round only collects the responses. `guess` gives the outcome from them.
- A round has no winner and no loser, and eliminates no one. It is isolated from the final-answer match: neither changes the other.

### Test cases (given / when / then)

Same three kinds as section 3. In all cases the partition `P` has global set `[1, 2, ..., 10]`, Final Answer Set `[1, 2]`, and Player Sets `[3, 4]` (position 1), `[5, 6]` (position 2), `[7, 8]` (position 3) and `[9, 10]` (position 4). There are 4 players and position 1 is the guesser, unless stated otherwise.

**Results: who is asked**

| # | Given | When | Then |
|---|---|---|---|
| G1 | guess `[5, 1]` | the round starts | 2, 3 and 4 must respond, in that order; position 2 is asked first; the round is not over |
| G9 | position 2 guesses `[7, 1]` | the round starts | 3, 4 and 1 must respond, in that order: it goes around once |
| G10 | position 4, the last one, guesses `[5, 1]` | the round starts | 1, 2 and 3 must respond, in that order |
| G11 | the smallest game: global set `[1, 2, 3]`, Final Answer Set `[1]`, Player Sets `[2]` and `[3]`; guess `[3]` | the round starts | Only position 2 must respond |
| G8 | a match where positions 1 and 2 are `Eliminated`; position 3 guesses `[5, 1]` | the round starts | 4, 1 and 2 must respond, in that order: eliminated players are asked too. The match is unchanged |

**Results: how it goes**

The responses come from the players who are asked, in order. The outcome is `outcomeOfGuessingResponseRound(round)`.

| # | Given (guess) | When | Then |
|---|---|---|---|
| G2 | `[5, 7]` | `Show 5` | Round is over: `5` shown by position 2. Position 3 is not asked, although it holds `7` |
| G3 | `[7, 1]` | `Skip` | Round is not over; position 3 is asked next |
| G4 | `[7, 8]` | `Skip`, then `Show 8` | Round is over: `8` shown by position 3, and 2 skipped. Position 4 is not asked |
| G5 | `[9, 1]` | `Skip`, `Skip`, then `Show 9` | Round is over: `9` shown by position 4, the last player; 2 and 3 skipped |
| G6 | `[1, 3]` | `Skip` three times | Round is over: nothing shown, and all three skipped |

**Invalid input**

| # | Given (guess) | When | Then (error) |
|---|---|---|---|
| I2 | `[5, 1]` | position 2 responds `Skip` | `InvalidResponse`; position 2 is still asked next; no response is kept |
| I3 | `[7, 1]` | position 2 responds `Show 7` | `InvalidResponse`; position 2 is still asked next; no response is kept |
| I5 | `[5, 99]` | the round starts | `InvalidGuess` (from `guess`); there is no round, and nobody is asked |

**Precondition failures**

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P3 | 1 player | the round starts | `playerCount >= 2`: there is nobody to respond |
| P4 | a round where an item was shown | `playGuessingResponseTurn` | `isGuessingResponseRoundOver(round) is false` |
| P5 | a round where every player skipped | `playGuessingResponseTurn` | `isGuessingResponseRoundOver(round) is false` |
| P6 | guess `[1, 3]`, a round of 5 players, positions 2 to 4 skipped | `playGuessingResponseTurn` | `playerSet is not none` (from `guessing-response`): position 5 has no Player Set |
| P7 | a round that is not over | `outcomeOfGuessingResponseRound` | `shown is not none or size(responses) is equal to size(responders)` (from `guess`) |
| P8 | position 5 guesses, with 4 players | the round starts | `position is from 1 to playerCount` |

### Pseudocode

```
record GuessingResponseRound = { guessAction, guess, required, responses }
    # required: the guessing responses that guess asks for, in order
    # responses: a PlayerResponse for each player who has responded

function startGuessingResponseRound(partition, guessAction, guess, playerCount):
    positions = positionsAfter(guessAction.actorPosition, playerCount)

    # InvalidGuess, if raised here, propagates: there is no round and nobody is asked
    required = requiredResponses(partition, guessAction, guess, positions)

    return GuessingResponseRound {
        guessAction,
        guess: copy of guess,
        required,
        responses: empty list
    }

function positionsAfter(position, playerCount):      # every position, starting after this one and going around once
    assert playerCount >= 2
    assert position is from 1 to playerCount
    return the positions from position + 1 to playerCount, followed by the positions from 1 to position
    # the first part is empty when position is the last one

function isGuessingResponseRoundOver(round):
    if round.responses is empty:
        return false
    last = the last of round.responses
    return last.response.type is Show, or size(round.responses) is equal to size(round.required)

function currentResponder(round):                    # the position of the player who is asked now
    assert isGuessingResponseRoundOver(round) is false
    return actorPosition of round.required[size(round.responses)]

function playGuessingResponseTurn(round, partition, response):
    position = currentResponder(round)

    # InvalidResponse, if raised here, propagates before anything changes
    accepted = acceptResponse(partition, position, round.guess, response)

    append PlayerResponse { position, response: accepted } to round.responses
    return round

function outcomeOfGuessingResponseRound(round):      # outcomeOfGuess asserts that the round is over
    return outcomeOfGuess(round.guessAction, round.guess, round.required, round.responses)
```

Notes:

- `requiredResponses`, `outcomeOfGuess` and `PlayerResponse` come from `guess`. `acceptResponse` comes from `guessing-response`.
- `positionsAfter` ends with the guesser, and `guess` leaves them out of the required responses. So who must respond is decided in one place.
- The round does not use player statuses, so eliminated players are asked too. In a match, the engine submits their response (see `action`).
- The response is an input, as the final answer is to `playFinalAnswerTurn`.
- The round never shows an item to anyone. Only `guess` decides who may see it.
