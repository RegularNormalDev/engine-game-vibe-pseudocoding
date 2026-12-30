# Sequential Main Turn: pseudocode

## 1. Responsibility

Define `SequentialMainTurn`, "I go, you go": one player must act, their move is resolved at once, and then the next player must act.

## 2. Domain rules

This file follows the blueprint of `turn`. It only says how the main turns go: a sub turn is the same in every turn type (see `sub-turn`).

| Question | Answer |
|---|---|
| Who must act now? | the player at the current position |
| What happens with a move? | It is one of the main actions available to the player, and it is resolved at once (see `main-turn`) |
| What happens when the time runs out, or the player is away? | the player loses that turn, and nothing else |
| What comes next? | the main turn of the next player in turn order who is still in the match |

- The turns go around: position 1, then 2, ..., then N, and then position 1 again. Each player got a random position when the match started (see `match`).
- Only `Active` players have main turns. The others are skipped.
- After a guess, the next main turn starts when its sub turn is over.
- The responses to a guess go around in the same order as the main turns, starting after the guesser. With 3 players, if player 1 guesses, the order is 2, 3. If player 2 guesses, it is 3, 1. Eliminated players are included.
- When everyone gives a Final Answer on their first turn, nobody gets a second turn. So a game with only Final Answers has at most one main turn for each player, if no time runs out.
- A player who never acts does not stop a match with time limits: their turns run out. If every player does it, the match never ends, unless the game has a limit of main turns (see `game-settings`). This is accepted for now.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (N, F, M, L, S, R, A, U):** the order of the players, who must act now, and the match that a move or a lost turn returns.
- **Invalid input (I):** an error is raised, and nothing changes.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

In all cases the partition `P` has Global Item Set `[1, 2, ..., 10]`, Final Answer Set `[1, 2]`, Player Sets `[3, 4]` (position 1), `[5, 6]` (position 2) and `[7, 8]` (position 3), and Remaining Item Set `[9, 10]`. There are 3 players and it is position 1's turn, unless stated otherwise.

The cases are played through `turn`, as in a real match. "Submits", "guesses", "responds" and "gives the Final Answer" mean `submitMove(SequentialMainTurn, match, P, ...)`, "the time runs out" means `runOutOfTime(SequentialMainTurn, match, P)`, "plays for the away player" means `playForAway(SequentialMainTurn, match, P)`, and "must act" is what `positionsToAct(SequentialMainTurn, match)` returns. When a case has several moves, each one is played on the match that the one before returned. When it does not say how the others respond to a guess, the guess is `[9, 10]` and everyone skips.

### 3.1 Turn order

| # | Given | When | Then |
|---|---|---|---|
| N1 | 4 players | `positionsAfter(1, 4)`, `positionsAfter(2, 4)` and `positionsAfter(4, 4)` | `[2, 3, 4, 1]`, `[3, 4, 1, 2]` and `[1, 2, 3, 4]`: it goes around once and ends with the same position |
| N2 | 2 players, the smallest match | `positionsAfter(1, 2)` | `[2, 1]` |
| F4 | position 1 is `Eliminated`, current is 2 | `advanceTurn` | Current becomes position 3 (order kept) |
| M4 | a new match | positions 1, 2 and 3 guess, one after the other | It is position 1's turn again: the turns go around |
| M10 | position 1 guessed | position 2 gives an incorrect Final Answer | Position 2 is `Eliminated` and its turn ends. It is position 3's turn, and it can guess or give a Final Answer |
| M11 | M10 | positions 3 and 1 guess | It is position 3's turn again: position 2 is skipped |
| M12 | positions 1 and 2 guessed | position 3, the last one, gives an incorrect Final Answer | Position 3 is `Eliminated`, and it is position 1's turn |
| M13 | everyone guessed twice | position 1 gives the Final Answer `[1, 2]` | Position 1 is the `Winner`, after 7 turns. The others stay `Active` |
| M15 | a new match | the players only guess, for 300 turns | The match is not over: a match has no limit of turns |
| M19 | a new match; position 2's answer is also incorrect | positions 1 and 2 give a Final Answer | Position 3 is the `Winner`, and nobody had a second turn |

### 3.2 Moves

| # | Given | When | Then |
|---|---|---|---|
| S1 | a new match | nothing yet | 1 must act |
| S2 | a new match | position 1 submits the guess `[7, 9]` | 2 must act: it is a sub turn |
| S3 | S2 | position 2 submits `Skip` | 3 must act |
| S4 | S3 | position 3 submits `Show 7` | 2 must act: the sub turn is over, and it is the main turn of position 2 |
| S5 | position 2 is `Eliminated` | position 1 submits the guess `[7, 9]` | 3 must act: the engine responded for position 2 |
| S6 | a new match | position 1 submits the incorrect Final Answer `[1, 3]` | 2 must act |
| S7 | a new match | position 1 submits the Final Answer `[1, 2]` | Nobody must act: the match is over |
| S8 | it is position 2's turn | position 2 submits the guess `[7, 1]` | 3 must act, and 1 is the next one to respond |

### 3.3 When the time runs out

| # | Given | When | Then |
|---|---|---|---|
| R1 | a new match | the time runs out | 2 must act. Position 1 lost that turn, and is still `Active` |
| L2 | position 2 is `Eliminated` | the time runs out | It is position 3's turn |
| L3 | it is the turn of position 3, the last one | the time runs out | It is position 1's turn: the turns go around |
| L4 | position 1 lost their turn | position 2 gives the Final Answer `[1, 2]` | Position 2 is the `Winner`, after 2 turns |
| R2 | position 1 guessed `[5, 6]`; the random state is `AlwaysLowest` in one match and `AlwaysHighest` in another | the time runs out for position 2 | The engine shows `5` in the first match and `6` in the second. It never skips |
| R3 | position 1 guessed `[7, 9]` | the time runs out for position 2 | The engine skips, because position 2 has neither item. 3 must act |
| R4 | position 1 guessed `[9, 10]` | the time runs out for positions 2 and 3 | Nothing was shown. 2 must act: it is their main turn |
| R5 | position 1 guessed `[5, 9]` | in one match the time runs out for position 2, in another position 2 submits `Show 5` | Every player sees exactly the same in both matches |
| R6 | a new match | the time runs out 300 times | The match is not over, everyone is `Active`, and 1 must act |
| R7 | position 1 lost a turn because the time ran out | it is their main turn again, and position 1 submits the Final Answer `[1, 2]` | Position 1 is the `Winner`: losing a turn has no other effect |

### 3.4 When a player is away

| # | Given | When | Then |
|---|---|---|---|
| A1 | a new match | the engine plays for the away player | 2 must act. The turn of position 1 is kept with the outcome `Away` and no action. Position 1 is still `Active` |
| A2 | position 1 guessed `[5, 6]`; `AlwaysLowest` | the engine plays for the away player, position 2 | The engine shows `5`, as in R2. 2 must act: it is their main turn |
| A3 | A2 | the engine plays for the away player again | 3 must act. Two turns are kept: the guess, and the one of position 2 with `Away` |
| A4 | A1 | the turns go around, and position 1 submits the Final Answer `[1, 2]` | Position 1 is the `Winner`: having been away has no other effect |

### 3.5 The match passed in stays as it was

| # | Given | When | Then (the returned match) |
|---|---|---|---|
| U1 | position 1 is `Eliminated`, current is 2 | `advanceTurn` | Current is position 3. In the match passed in, it is still 2, and nothing else is different |

### 3.6 Invalid input

| # | Given | When | Then (error) |
|---|---|---|---|
| I1 | a new match | position 2 submits a guess | `InvalidActor`; 1 must still act |
| I2 | position 1 guessed `[5, 7]` | position 1 submits another guess, or position 3 submits `Show 7` | `InvalidActor`; 2 must still act |
| I3 | position 1 guessed `[5, 7]` | position 2 submits `Skip`, and then `Show 5` | `InvalidResponse`, and 2 must still act. Then `Show 5` is accepted |
| I4 | R3 | position 2 submits `Skip`, too late | `InvalidActor`; 3 must still act |
| I5 | position 1 is `Eliminated`, and it is position 2's turn | position 1 submits a guess | `InvalidActor`; 2 must still act |
| I6 | S7, so the match is over | any player submits a guess | `InvalidActor` |

### 3.7 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | S7, so the match is over | the time runs out | `positionsToAct(turnType, match) is not empty` (from `turn`) |
| P3 | 1 player | `positionsAfter(1, 1)` | `playerCount >= 2` |
| P8 | 4 players | `positionsAfter(5, 4)` | `position is from 1 to playerCount` |

## 4. Pseudocode

```
SequentialMainTurn = TurnType {
    name: "SequentialMainTurn",
    positionsToAct: positionsToActInSequentialMainTurn,
    playMove: playMoveInSequentialMainTurn,
    playLostTurn: playLostTurnInSequentialMainTurn,
    nextTurn: nextTurnInSequentialMainTurn
}

function positionsToActInSequentialMainTurn(match):
    return [match.currentPosition]

function playMoveInSequentialMainTurn(match, partition, position, move):
    # position is the current one, because submitMove checked it
    positions = positionsAfter(position, size(match.players))      # if the others must respond, the next player is first
    return playMainAction(match, partition, move, positions)

function playLostTurnInSequentialMainTurn(match, partition, outcome):
    return loseMainTurn(match, outcome)

function nextTurnInSequentialMainTurn(match, partition):
    return advanceTurn(match)

function advanceTurn(match):                         # to the next Active player, going around
    for each position in positionsAfter(match.currentPosition, size(match.players)):
        if playerAt(match, position).status is Active:
            return copy of match with currentPosition: position
    # always found: a match that is not over has at least 2 Active players

function positionsAfter(position, playerCount):      # every position, starting after this one and going around once
    assert playerCount >= 2
    assert position is from 1 to playerCount
    return the positions from position + 1 to playerCount, followed by the positions from 1 to position
    # the first part is empty when position is the last one
```

Notes:

- `TurnType` comes from `turn`, `playMainAction` and `loseMainTurn` come from `main-turn`, and `playerAt` comes from `match`.
- Every turn type receives the partition in `playLostTurn` and `nextTurn`, in case it has to play a move that was waiting. In "I go, you go" no move ever waits, so it is not used.
- A move of a main turn is a `ChosenAction`. `main-turn` checks it.
- `positionsAfter` ends with the same position. For the responses, `requiredActions` of `action` leaves that player out.
- This file holds no rule about guesses or Final Answers. It only says whose main turn comes next, and in what order the others respond.
