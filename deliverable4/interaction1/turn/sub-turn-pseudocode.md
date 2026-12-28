# Sub Turn: pseudocode

## 1. Responsibility

Let the other players respond to a guess, one at a time, and end at the first shown item or after the last player.

### Engine rules, and what is only for testing

`turn` was created to make this delivery playable. A real match needs everything in this file, but the rules have their simplest form, so the next delivery must review them.

| Engine rule | Where | To review |
|---|---|---|
| Who must respond, and in what order | `startGuessingResponseRound`, `positionsAfter`, `currentResponder`, `GuessingResponseRound` | One player at a time, so a slow player holds up everyone else |
| When the sub turn ends | `playGuessingResponseTurn`, `isGuessingResponseRoundOver`, `outcomeOfGuessingResponseRound` | Only with a shown item or after the last player. There is no time limit, and no rule for a player who leaves before responding |
| The engine responds for an eliminated player | `randomResponse` | The response is random and immediate |

**Only for testing:** the configs also use `randomResponse` for their opponents. The function stays, but that use goes away with the configs.

## 2. Domain rules

In a sub turn the other players do a chained action while the main turn waits (see `action`). Today the guessing response is the only chained action, so the only sub turn is the guessing response round: the responses to one guess. The main turns are in `turn-flow`.

- A `GuessingResponseRound` starts when a player guesses. That player is the guesser.
- `guess` checks the guess and says which responses it requires. An invalid guess raises `InvalidGuess`, so the round does not start and nobody is asked.
- The player after the guesser responds first, then the next ones, going around once. With 3 players, if player 1 guesses, the order is 2, 3. If player 2 guesses, it is 3, 1.
- The guesser does not respond. Every other player does, eliminated ones included, and each responds at most once.
- `guessing-response` decides which responses are allowed. This module only passes the turn on.
- A `Skip` passes the turn to the next player.
- The first `Show` ends the round. Later players are not asked, even if they hold a guessed item.
- If the last player skips, the round ends with nothing shown.
- The round only collects the responses. `guess` gives the outcome from them.
- Every response gives a new round, and the round that was passed in stays as it was.
- A round has no winner and no loser, and eliminates no one.
- The round does not know who is eliminated. `turn-flow` does, and there the engine responds for those players with a random allowed response.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (G):** the round goes on or ends as the rules say, and the round that was passed in stays as it was.
- **Invalid input (I):** an error from `guess` or `guessing-response` propagates, and nothing changes.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

In all cases the partition `P` has Global Item Set `[1, 2, ..., 10]`, Final Answer Set `[1, 2]`, and Player Sets `[3, 4]` (position 1), `[5, 6]` (position 2), `[7, 8]` (position 3) and `[9, 10]` (position 4). There are 4 players and position 1 is the guesser, unless stated otherwise.

When a case has several responses, each one is played on the round that the one before returned.

### 3.1 Results

**Who is asked**

| # | Given | When | Then |
|---|---|---|---|
| G1 | guess `[5, 1]` | the round starts | 2, 3 and 4 must respond, in that order; position 2 is asked first; the round is not over |
| G9 | position 2 guesses `[7, 1]` | the round starts | 3, 4 and 1 must respond, in that order: it goes around once |
| G10 | position 4, the last one, guesses `[5, 1]` | the round starts | 1, 2 and 3 must respond, in that order |
| G11 | the smallest game: Global Item Set `[1, 2, 3]`, Final Answer Set `[1]`, Player Sets `[2]` and `[3]`; guess `[3]` | the round starts | Only position 2 must respond |

**How it goes**

The responses come from the players who are asked, in order. The outcome is `outcomeOfGuessingResponseRound(round)`.

| # | Given (guess) | When | Then |
|---|---|---|---|
| G2 | `[5, 7]` | `Show 5` | Round is over: `5` shown by position 2. Position 3 is not asked, although it holds `7` |
| G3 | `[7, 1]` | `Skip` | Round is not over; position 3 is asked next |
| G4 | `[7, 8]` | `Skip`, then `Show 8` | Round is over: `8` shown by position 3, and 2 skipped. Position 4 is not asked |
| G5 | `[9, 1]` | `Skip`, `Skip`, then `Show 9` | Round is over: `9` shown by position 4, the last player; 2 and 3 skipped |
| G6 | `[1, 3]` | `Skip` three times | Round is over: nothing shown, and all three skipped |

**A random response**

| # | Given (guess) | When | Then |
|---|---|---|---|
| G12 | `[5, 6]`; `randomInteger` returns the lowest value, then the highest | `randomResponse(round, P, randomInteger)` twice | `Show 5`, then `Show 6`. The round does not change, because nobody has responded yet |
| G13 | `[5, 1]`, then `[7, 1]` | `randomResponse(round, P, randomInteger)` for each | `Show 5`, then `Skip`: the only allowed response each time |

**The round passed in stays as it was**

| # | Given (guess) | When | Then |
|---|---|---|---|
| G14 | `[7, 1]` | `playGuessingResponseTurn(round, P, Skip)` | In the returned round, position 2 skipped and position 3 is asked. In the round passed in, there is no response and position 2 is still asked |

### 3.2 Invalid input

| # | Given (guess) | When | Then (error) |
|---|---|---|---|
| I2 | `[5, 1]` | position 2 responds `Skip` | `InvalidResponse`; position 2 is still asked next; no response is kept |
| I3 | `[7, 1]` | position 2 responds `Show 7` | `InvalidResponse`; position 2 is still asked next; no response is kept |
| I5 | `[5, 99]` | the round starts | `InvalidGuess` (from `guess`); there is no round, and nobody is asked |

### 3.3 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P3 | 1 player | the round starts | `playerCount >= 2`: there is nobody to respond |
| P4 | a round where an item was shown | `playGuessingResponseTurn` | `isGuessingResponseRoundOver(round) is false` |
| P5 | a round where every player skipped | `playGuessingResponseTurn` | `isGuessingResponseRoundOver(round) is false` |
| P6 | guess `[1, 3]`, a round of 5 players, positions 2 to 4 skipped | `playGuessingResponseTurn` | `playerSet is not none` (from `guessing-response`): position 5 has no Player Set |
| P7 | a round that is not over | `outcomeOfGuessingResponseRound` | `shown is not none or size(responses) is equal to size(responders)` (from `guess`) |
| P8 | position 5 guesses, with 4 players | the round starts | `position is from 1 to playerCount` |

## 4. Pseudocode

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

    # InvalidResponse, if raised here, propagates: there is no new round
    accepted = acceptResponse(partition, position, round.guess, response)

    return copy of round with responses: round.responses followed by [PlayerResponse { position, response: accepted }]

function randomResponse(round, partition, randomInteger):    # one allowed response of the player who is asked now
    allowed = allowedResponses(matchingItems(partition, currentResponder(round), round.guess))
    return automaticMove(allowed, randomInteger)

function outcomeOfGuessingResponseRound(round):      # outcomeOfGuess asserts that the round is over
    return outcomeOfGuess(round.guessAction, round.guess, round.required, round.responses)
```

Notes:

- `requiredResponses`, `outcomeOfGuess` and `PlayerResponse` come from `guess`. `acceptResponse`, `allowedResponses` and `matchingItems` come from `guessing-response`, and `automaticMove` comes from `action`.
- `positionsAfter` ends with the guesser, and `guess` leaves them out of the required responses. So who must respond is decided in one place. `turn-flow` uses it too, because the main turns go around in the same way.
- A response is an input, as the final answer is to `playFinalAnswerTurn`. `randomResponse` only gives one for a player who does not choose: the engine uses it for eliminated players, and the configs use it for their opponents.
- The round never shows an item to anyone. Only `guess` decides who may see it.
