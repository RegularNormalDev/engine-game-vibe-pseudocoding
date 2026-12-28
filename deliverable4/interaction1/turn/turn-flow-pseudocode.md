# Turn Flow: pseudocode

## 1. Responsibility

Decide whose main turn it is, let that player guess or give a Final Answer, and end the match when there is a winner.

### Engine rules, and what is only for testing

`turn` was created to make this delivery playable. A real match needs everything in this file, but the rules have their simplest form, so the next delivery must review them.

| Engine rule | Where | To review |
|---|---|---|
| Who plays first, and in what order | `startMatch`, `advanceTurn`, `currentPlayer`, `playerAt`, `Player` | Position 1 always starts. Only eliminated players are skipped: there is no status for a player who left |
| One main action per turn | `playMainAction`, `startMainTurn`, `ChosenAction`, `InvalidMainAction` | There is no time limit, and nobody can pass their turn. After an invalid choice, the player can try again as often as they want |
| How a match ends | `playFinalAnswerTurn`, `matchWithStatus`, `isMatchOver` | Only a winner ends it. If nobody ever gives a Final Answer, the match never ends |
| The main turn waits for the responses to a guess | `startGuessTurn`, `respondToGuess`, `continueGuessTurn` | It waits for as long as a player takes. For an eliminated player, the engine responds at once |
| What each player knows | `matchSeenBy`, `playedTurnSeenBy`, `PlayerView`, `PlayedTurn` | Every finished turn stays visible, so nobody has to remember anything. Eliminated players see the same as the others |
| Who keeps the match and its sets | `Match` | The match does not keep its `Partition`. Today a config keeps it and passes it in each time |

**Only for testing:** no function. Among the domain rules, only the one about the isolated Final Answer flow.

## 2. Domain rules

### The match

- A `Player` is `{ position, status }`. `position` is an integer from 1 to N with no gaps. `status` is `Active`, `Eliminated`, or `Winner`.
- Name and other player data are out of scope for now.
- A `Match` has at least 2 players (precondition).
- Main turns go in order: position 1, then 2, ..., then N, and then position 1 again. Only `Active` players take turns; the others are skipped.
- On their turn, a player picks one main action, a guess or a Final Answer. Then the turn passes to the next `Active` player, who picks again.
- There is no limit of turns. Only a `Winner` ends a match, and a match has exactly one.
- The match does not own the sets of items. Its functions receive the `Partition` (see `item-collection`).
- Modules are client-agnostic. Every choice of a player is an input, the same way for every position.
- An invalid choice raises an error and changes nothing, so the same player still has to choose.
- Every move gives a new match, and the match that was passed in stays as it was. The caller goes on with the new one.

### A turn with a Final Answer

- The outcome comes from `final-answer`: `outcomeOfFinalAnswer` and `outcomeForRemainingPlayers`. This module applies the outcome to player statuses but does not decide it.
- A correct answer makes the player the `Winner` and ends the match at once.
- An incorrect answer makes the player `Eliminated`, so nobody gives a second Final Answer.
- A player who becomes the only `Active` player is made `Winner` at once, before any further turn, so no match ends with zero winners. This runs only after an elimination, never after a correct answer.
- When everyone gives a Final Answer on their first turn, nobody gets a second turn. That is the isolated Final Answer flow (see `isolated-config`).

### A turn with a guess

- A guess starts a sub turn, in which the other players respond (see `sub-turn`). The main turn waits: no main action is possible until the sub turn is over.
- Players still in the match give their own response. For an eliminated player the engine responds at once, with a random allowed response (see `action`).
- When the sub turn is over, the turn passes.
- A guess changes no status and never ends the match, even when the guessed items are the same as the items of the Final Answer Set.

### Who knows what

| What | Who knows it |
|---|---|
| Whose turn it is, and who is still in the match | everyone |
| Every guess and its outcome | everyone, with `Hidden` instead of the shown item for those who may not see it (see `guess`) |
| Every Final Answer: who gave it, its items, and whether it was correct | everyone |
| A Player Set | only the player who holds it |
| The Final Answer Set | nobody until there is a winner, and then everyone |

- The engine never says which items of an incorrect Final Answer were incorrect, not even to the player who gave it.
- Eliminated players can watch, and they see what any other player sees.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (F, M, V, U):** the returned match is as the rules say, a player sees what they may know, or the match that was passed in stays as it was.
- **Invalid input (I):** an error is raised, and nothing changes.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

In all cases the partition `P` has:

- Global Item Set `[1, 2, ..., 10]`
- Final Answer Set `[1, 2]`
- Player Sets `[3, 4]` (position 1), `[5, 6]` (position 2) and `[7, 8]` (position 3)
- Remaining Item Set `[9, 10]`

There are 3 players and it is position 1's turn, unless stated otherwise.

In sections 3.2 to 3.6, "guesses" and "gives the Final Answer" mean `playMainAction` with that `ChosenAction`, and "responds" means `respondToGuess`.

When a case has several moves, each one is played on the match that the one before returned, unless stated otherwise.

### 3.1 Turns with a Final Answer

| # | Given | When | Then |
|---|---|---|---|
| F1 | `startMatch(3)` | read the match | 3 players, all `Active`; current player is position 1 |
| F2 | match of 3 players, current is 1 | `playFinalAnswerTurn` with a correct answer from position 1 | Position 1 is the only `Winner`; `isMatchOver` is true |
| F3 | match of 3 players, current is 1 | `playFinalAnswerTurn` with an incorrect answer | Position 1 is `Eliminated`; current becomes position 2 |
| F4 | position 1 is `Eliminated`, current is 2 | `advanceTurn` | Current becomes position 3 (order kept) |
| F5 | 3 players; the answers for positions 1 and 2 are incorrect, position 2's comes from `pickRandomItems` with a fixed random source | `playFinalAnswerTurn` twice | Position 3, the last `Active` player, is never asked to answer: it becomes `Winner` automatically after the second `playFinalAnswerTurn`; the match is over with exactly one `Winner` |
| F6 | 2 players, position 1 incorrect | `playFinalAnswerTurn` | Position 1 `Eliminated`; position 2 is the only `Active` player and is `Winner` automatically |
| F7 | 2 players, current is 1 | `playFinalAnswerTurn` with a correct answer | Position 1 is `Winner`; position 2 stays `Active`; exactly one `Winner` |
| F8 | 3 players, position 1 incorrect, then position 2 correct | `playFinalAnswerTurn` twice | Only position 2 is `Winner`; position 3 stays `Active`; exactly one `Winner` |

### 3.2 Turns with a guess

| # | Given | When | Then |
|---|---|---|---|
| M1 | a new match | position 1 guesses `[5, 7]` | A sub turn starts and position 2 is asked. It is still position 1's turn |
| M2 | M1 | position 2 responds `Show 5` | The sub turn is over and the turn passes to position 2. The turn is kept with its outcome, and everyone is still `Active` |
| M3 | a new match | position 1 guesses `[1, 2]`, the same items as the Final Answer Set, and positions 2 and 3 respond `Skip` | Nothing is shown. The match is not over, and it is position 2's turn |
| M4 | a new match | positions 1, 2 and 3 guess, one after the other | It is position 1's turn again: the turns go around |
| M5 | position 2 is `Eliminated` | position 1 guesses `[5, 9]` | The engine responds for position 2 at once and shows `5`. Nobody is asked, and it is position 3's turn |
| M6 | position 2 is `Eliminated` | position 1 guesses `[7, 9]` | The engine skips for position 2, and position 3 is asked |
| M7 | position 3 is `Eliminated` | position 1 guesses `[7, 9]`, and position 2 responds `Skip` | The engine responds for position 3 and shows `7`. It is position 2's turn |
| M8 | position 2 is `Eliminated`; `randomInteger` returns the lowest value in one match and the highest in another | position 1 guesses `[5, 6]` | The engine shows `5` in the first match and `6` in the second: it picks at random |
| M9 | 4 players, where position 4 holds `[9, 10]`; positions 1 and 2 are `Eliminated` | position 3 guesses `[5, 1]`, and position 4 responds `Skip` | The engine responds for both: it skips for position 1 and shows `5` for position 2. It is position 4's turn |

### 3.3 Both main actions in one match

| # | Given | When | Then |
|---|---|---|---|
| M10 | position 1 guessed | position 2 gives an incorrect Final Answer | Position 2 is `Eliminated` and its turn ends. It is position 3's turn, and it can guess or give a Final Answer |
| M11 | M10 | positions 3 and 1 guess | It is position 3's turn again: position 2 is skipped |
| M12 | positions 1 and 2 guessed | position 3, the last one, gives an incorrect Final Answer | Position 3 is `Eliminated`, and it is position 1's turn |
| M13 | everyone guessed twice | position 1 gives the Final Answer `[1, 2]` | Position 1 is the `Winner`, after 7 turns. The others stay `Active` |
| M14 | the smallest game: Global Item Set `[1, 2, 3]`, Final Answer Set `[1]`, Player Sets `[2]` and `[3]`; both players guessed | position 1 gives the incorrect Final Answer `[3]` | Position 2 is the `Winner` at once, without giving a Final Answer |
| M15 | a new match | the players only guess, for 300 turns | The match is not over: there is no limit of turns |

### 3.4 Who knows what

`When` is always `matchSeenBy(match, P, viewerPosition)`, for viewers 1, 2 and 3 unless stated otherwise.

| # | Given | Then |
|---|---|---|
| V1 | a new match, viewer 1 | They hold `[3, 4]`. Everyone is `Active` and no turn is finished. The Final Answer Set has 2 items and is `Hidden` |
| V2 | position 1 guessed `[7, 9]`, position 2 skipped and position 3 showed `7` | 1 and 3 see `7`, and 2 sees `Hidden`. All three see who guessed, the guess, who skipped and who showed an item |
| V3 | position 1 gave the incorrect Final Answer `[1, 3]` | All three see `[1, 3]`, that it `Lost`, and that position 1 is `Eliminated`. The Final Answer Set is still `Hidden`, also for position 1 |
| V4 | position 1 gave the Final Answer `[1, 2]` | All three see the Final Answer Set `[1, 2]` |
| V5 | positions 1 and 2 gave incorrect Final Answers, so position 3 is the `Winner` | All three see the Final Answer Set `[1, 2]` |
| V6 | two matches: `P`, and one with Final Answer Set `[1, 9]` where position 3 holds `[7, 10]`. In both, position 1 guessed `[5, 7]` and position 2 showed `5`. Viewer 1 | Exactly the same in both matches: nothing tells position 1 which one they are in |
| V7 | position 1 guessed `[5, 7]` and position 2 showed `5`. Viewer 1 changes everything in what they got | The match does not change: a player only gets copies |

### 3.5 The match passed in stays as it was

`Then` says what the returned match is. In every case, the match passed in is also compared with how it was before the call: nothing in it is different.

| # | Given | When | Then (the returned match) |
|---|---|---|---|
| U1 | position 1 is `Eliminated`, current is 2 | `advanceTurn` | Current is position 3. In the match passed in, it is still 2 |
| U2 | a new match | `playFinalAnswerTurn` with the incorrect answer `[1, 3]` | Position 1 is `Eliminated`, one turn is kept, and current is 2. In the match passed in, everyone is `Active`, no turn is kept, and current is 1 |
| U3 | a new match | `startGuessTurn` with `[5, 7]` | A sub turn is open and position 2 is asked. The match passed in has no sub turn |
| U4 | position 1 guessed `[7, 9]`, so position 2 is asked | `respondToGuess` with `Skip` | Position 2 skipped and position 3 is asked. In the match passed in, nobody has responded and position 2 is still asked |
| U5 | position 2 is `Eliminated`, and `subTurn` is a round that just started, for the guess `[5, 9]` by position 1 | `continueGuessTurn` | The engine showed `5`, the turn is kept, and it is position 3's turn. In the match passed in, the round is still open, with no responses |
| U6 | a new match | `playMainAction` twice on this same match: with the guess `[5, 7]`, and with the Final Answer `[1, 2]` | Two different matches: in one, position 2 is asked. In the other, position 1 is the `Winner`. A move can be tried without spoiling the match |

### 3.6 Invalid input

| # | Given | When | Then (error) |
|---|---|---|---|
| I1 | match of 3 players, current is 1 | `playFinalAnswerTurn` with an empty answer, a duplicate, an item not in the Global Item Set, or an answer with a different size | `InvalidFinalAnswer` propagates; no player status changes; no turn is kept; current player is still 1 |
| I6 | a new match | position 1 guesses `[5, 99]` | `InvalidGuess`; no sub turn starts, no turn is kept, and it is still position 1's turn |
| I7 | position 1 guessed `[5, 1]`, so position 2 is asked | position 2 responds `Skip` | `InvalidResponse`; position 2 is still asked |
| I8 | a new match | position 1 picks `GuessingResponseAction` | `InvalidMainAction` (a main action is a guess or a Final Answer); it is still position 1's turn |

### 3.7 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | `startMatch(1)` | start the match | `playerCount >= 2` |
| P2 | any match where `isMatchOver` is true | `playFinalAnswerTurn` | `isMatchOver(match) is false` |
| P9 | any match where `isMatchOver` is true | `startGuessTurn` | `isMatchOver(match) is false` |
| P10 | position 1 guessed `[5, 7]`, so position 2 is asked | position 1 gives a Final Answer, or guesses again | `match.subTurn is none`: the main turn waits |
| P11 | nobody guessed | `respondToGuess` | `match.subTurn is not none` |
| P12 | a partition with no Player Sets | `matchSeenBy` | `playerSet is not none` |

## 4. Pseudocode

```
record Player       = { position, status }       # status: Active | Eliminated | Winner
record ChosenAction = { kind, move }             # the main action a player picks on their turn, and its move
record PlayedTurn   = { action, move, outcome }  # outcome: a GuessOutcome, or Won or Lost for a Final Answer
record Match        = { players, currentPosition, subTurn, playedTurns }
    # subTurn: the GuessingResponseRound of the current guess, or none
    # playedTurns: a PlayedTurn for every finished main turn, in order
record PlayerView   = { position, playerSet, globalItemSet, finalAnswerSetSize, players, currentPosition, playedTurns, finalAnswerSet }
    # what one player may know of the match; finalAnswerSet: Hidden until there is a winner

error InvalidMainAction(reason)
```

### The match

```
function startMatch(playerCount):
    assert playerCount >= 2
    players = empty list
    for position from 1 to playerCount:
        append Player { position: position, status: Active } to players
    return Match { players, currentPosition: 1, subTurn: none, playedTurns: empty list }

function isMatchOver(match):
    # a match is over exactly when its one Winner exists
    return any player in match.players has status Winner

function playerAt(match, position):
    return the player in match.players at position

function currentPlayer(match):
    return playerAt(match, match.currentPosition)

function advanceTurn(match):                     # to the next Active player, going around
    for each position in positionsAfter(match.currentPosition, size(match.players)):
        if playerAt(match, position).status is Active:
            return copy of match with currentPosition: position
    # always found: a match that is not over has at least 2 Active players

function matchWithStatus(match, position, status):    # the same match, where the player at position has this status
    players = empty list
    for each player in match.players:
        if player.position is equal to position:
            append copy of player with status: status to players
        else:
            append player to players
    return copy of match with players: players

function playMainAction(match, partition, chosen, randomInteger):    # chosen: the ChosenAction of the current player
    if chosen.kind is GuessAction:
        return startGuessTurn(match, partition, chosen.move, randomInteger)
    if chosen.kind is FinalAnswerAction:
        return playFinalAnswerTurn(match, partition, chosen.move)
    raise InvalidMainAction("a main action is a guess or a Final Answer")

function startMainTurn(match, kind):             # what both main actions check first
    assert isMatchOver(match) is false
    assert match.subTurn is none                 # the main turn waits until its sub turn is over
    player = currentPlayer(match)
    return startMainAction(kind, player.position, player.status is Eliminated)
```

### A turn with a Final Answer

```
function playFinalAnswerTurn(match, partition, finalAnswer):
    action = startMainTurn(match, FinalAnswerAction)

    # InvalidFinalAnswer, if raised here, propagates: there is no new match
    outcome = outcomeOfFinalAnswer(partition, finalAnswer)

    turn = PlayedTurn { action, move: copy of finalAnswer, outcome }
    afterAnswer = copy of match with playedTurns: match.playedTurns followed by [turn]
    if outcome is Won:
        return matchWithStatus(afterAnswer, match.currentPosition, Winner)     # match over; no automatic win for anyone else

    afterElimination = matchWithStatus(afterAnswer, match.currentPosition, Eliminated)
    activePlayers = every player in afterElimination.players with status Active    # never empty, and no Winner exists here
    if outcomeForRemainingPlayers(size(activePlayers)) is Won:
        lastPlayer = the only one of activePlayers
        return matchWithStatus(afterElimination, lastPlayer.position, Winner)  # match over: that player does not need to answer

    return advanceTurn(afterElimination)
```

### A turn with a guess

```
function startGuessTurn(match, partition, guess, randomInteger):
    guessAction = startMainTurn(match, GuessAction)

    # InvalidGuess, if raised here, propagates: there is no new match
    round = startGuessingResponseRound(partition, guessAction, guess, size(match.players))

    return continueGuessTurn(copy of match with subTurn: round, partition, randomInteger)

function respondToGuess(match, partition, response, randomInteger):    # the response of the player who is asked now
    assert match.subTurn is not none

    # InvalidResponse, if raised here, propagates: there is no new match
    round = playGuessingResponseTurn(match.subTurn, partition, response)

    return continueGuessTurn(copy of match with subTurn: round, partition, randomInteger)

function continueGuessTurn(match, partition, randomInteger):           # after the guess, and after each response
    round = match.subTurn
    while isGuessingResponseRoundOver(round) is false:
        responder = playerAt(match, currentResponder(round))
        if moveSubmitter(responder.status is Eliminated) is Actor:
            return copy of match with subTurn: round     # wait for this player's own response
        response = randomResponse(round, partition, randomInteger)     # the engine responds for an eliminated player
        round = playGuessingResponseTurn(round, partition, response)

    turn = PlayedTurn { action: round.guessAction, move: round.guess, outcome: outcomeOfGuessingResponseRound(round) }
    afterGuess = copy of match with subTurn: none, playedTurns: match.playedTurns followed by [turn]
    return advanceTurn(afterGuess)
```

### Who knows what

```
function matchSeenBy(match, partition, viewerPosition):
    playerSet = findSubset(partition, PlayerSet, viewerPosition)
    assert playerSet is not none                 # precondition: the viewer is a player of this match
    finalAnswerSet = findSubset(partition, FinalAnswerSet)

    view = PlayerView {
        position: viewerPosition,
        playerSet: copy of playerSet.items,
        globalItemSet: copy of partition.globalItemSet,
        finalAnswerSetSize: size(finalAnswerSet.items),
        players: copy of match.players,
        currentPosition: match.currentPosition,
        playedTurns: playedTurnSeenBy(turn, viewerPosition) for each turn in match.playedTurns,
        finalAnswerSet: Hidden
    }
    if isMatchOver(match):
        view.finalAnswerSet = copy of finalAnswerSet.items
    return view

function playedTurnSeenBy(turn, viewerPosition):
    seen = copy of turn
    if turn.action.kind is GuessAction:
        seen.outcome = guessOutcomeSeenBy(seen.outcome, viewerPosition)
    return seen                                  # everyone sees a Final Answer and whether it won
```

Notes:

- `startMainAction` and `moveSubmitter` come from `action`. `GuessAction` and `guessOutcomeSeenBy` come from `guess`, and `FinalAnswerAction` comes from `final-answer`. The round, `positionsAfter` and `randomResponse` come from `sub-turn`.
- `playFinalAnswerTurn` and `respondToGuess` take the move as an input for whichever player has to act. The caller gets it from that player, or at random for an opponent.
- A `PlayerView` holds only copies, so nobody can change the match through it.
- `currentPosition` is also who is guessing while a sub turn is open, because the main turn waits. When the match is over, it stays on the last player who had a turn.
- The automatic win of the last player is not a turn, so it is not in `playedTurns`. The statuses show it.
- The match-over check is the only place that ends the match.
