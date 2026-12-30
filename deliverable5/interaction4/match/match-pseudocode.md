# Match: pseudocode

## 1. Responsibility

Hold the players and the finished turns of a match, say when it is over, and give each player only what they may know of it.

### What is still to review

These rules are still in their simplest form:

| Rule | Where | Still to review |
|---|---|---|
| How a match ends | `isMatchOver` | Only a winner ends it. If nobody ever gives a Final Answer, the match never ends. Only a game can have a limit of main turns (see `game-session`) |
| What each player knows | `matchSeenBy`, `playedTurnSeenBy`, `PlayerView`, `PlayedTurn` | Every finished turn stays visible, so nobody has to remember anything. Eliminated players see the same as the others |

## 2. Domain rules

### The match

- A `Player` is `{ position, status }`. `position` is an integer from 1 to N with no gaps. `status` is `Active`, `Eliminated`, or `Winner`.
- Name and other player data are out of scope for now.
- A `MatchState` is a match at one moment: its players, whose turn it is, the open sub turn, the finished turns and the random state. It has at least 2 players (precondition). In the pseudocode, `match` is always a `MatchState`.
- When a match starts, each player gets a random position. These rules only see positions: who has which one is kept in `game-session`.
- Only a `Winner` ends a match, and a match has exactly one. The match has no limit of turns. A game can stop before there is a winner (see `game-session`), and then its match is not over.
- The last `Active` player wins at once, without any action, so no match ends with zero winners. This happens only after an elimination, never after another player has won.
- A match has a list of main actions, given when it starts. This module does not know which ones they are: a new one needs no change here. Today all of them are always available. A later condition can leave one out.
- The match does not own the sets of items: `game-session` keeps both. The functions that need them receive the `Partition` (see `item-collection`).
- The match keeps every finished main turn, in order.
- The match keeps the random state for the next random choice, such as the response of an eliminated player (see `randomness`). It is only data. A rule that makes a random choice returns a new match with the next one, as it does with everything else that changes.
- This module does not decide what a move does (see `main-turn`), or who is next (see `turn`).
- A change gives a new `MatchState`, and the one that was passed in stays as it was. The caller goes on with the new one. It is the next state of the same match, and that is what "returns a new match" means in every module.

### Who knows what

| What | Who knows it |
|---|---|
| Whose turn it is, and who is still in the match | everyone |
| Which main actions are available | everyone |
| An open sub turn: the main action and its move, who has acted, and who must act now | everyone |
| What a player submitted in an open sub turn | nobody else, until the outcome says it |
| Which moves are allowed in an open sub turn | only the player who must act now, because the list can tell what they hold |
| Every main turn that was lost, and why: the time ran out, or the player was away | everyone |
| Every main action: who did it, its move and its outcome | everyone, with `Hidden` instead of what a player may not know. The module of the action decides it. For example, a guess hides the shown item (see `guess`) |
| A Player Set | only the player who holds it |
| The Final Answer Set | nobody until there is a winner, and then everyone |
| The random state | nobody, not even when the match is over. With it, a player could work out what a bot or the engine will do next, and also every set |

- For a guess, an open sub turn hides nothing new: while it is open, everyone who has acted skipped. For another chained action, such as a vote, the last players would know how the others voted.
- Eliminated players can watch, and they see what any other player sees.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into two kinds, tested differently:

- **Results (O, F, W, V, U):** the positions or the returned match are as the rules say, a player sees what they may know, or the match that was passed in stays as it was.
- **Invalid input:** none. This module receives no moves.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

In all cases the partition `P` has:

- Global Item Set `[1, 2, ..., 10]`
- Final Answer Set `[1, 2]`
- Player Sets `[3, 4]` (position 1), `[5, 6]` (position 2) and `[7, 8]` (position 3)
- Remaining Item Set `[9, 10]`

There are 3 players and it is position 1's turn, unless stated otherwise. `mainActions` is `[GuessAction, FinalAnswerAction]`, and the moves that a case mentions are played through `turn`, with `SequentialMainTurn`.

### 3.1 Positions

`When` is always `drawPositions(playerCount, randomState)`. The result has one position for each player, in the order in which they joined.

| # | Given | Then |
|---|---|---|
| O1 | 3 players; `AlwaysLowest` | `[1, 2, 3]` |
| O2 | 3 players; `AlwaysHighest` | `[3, 1, 2]`: the first player who joined gets position 3, so the second one plays first |
| O3 | 2 players, the smallest match; `AlwaysHighest` | `[2, 1]` |
| O4 | 3 players; 3000 calls, starting with the seed 1; each one uses the random state that the one before returned | Every player gets position 1 at least 800 times (1000 expected), so nobody is more likely to play first |

### 3.2 The match

| # | Given | When | Then |
|---|---|---|---|
| F1 | 3 players | `startMatch(3, mainActions, randomState)` | 3 players, all `Active`. It is position 1's turn, no turn is finished, and the match is not over. It has those main actions and that random state |
| F9 | a new match | `matchWithStatus(match, 2, Eliminated)` | Only position 2 is `Eliminated`, and the match is not over |
| F10 | a new match | `matchWithStatus(match, 3, Winner)` | Position 3 is the `Winner`, and `isMatchOver` is true |
| F11 | a match where one turn is finished, and it is position 2's turn | `matchWithPlayedTurn(match, action, [1, 3], Lost)`, where `action` is a Final Answer by position 2 | Two turns are kept. The last one is by position 2, with that action, move and outcome |
| W3 | 1 player remaining | `outcomeForRemainingPlayers(1)` | `Won` (no action needed) |
| W4 | 2 players remaining | `outcomeForRemainingPlayers(2)` | `Undecided` |
| F12 | a new match, and one that started with only `FinalAnswerAction` | `availableMainActions(match)` for each | A guess and a Final Answer, and then only a Final Answer |

### 3.3 Who knows what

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
| V8 | position 1 lost their turn, and then position 2 guessed `[7, 9]` and position 3 showed `7` | All three see that position 1 lost their turn. The guess is seen as in V2: 2 and 3 see `7`, and 1 sees `Hidden` |
| V9 | a finished turn of a made-up main action, whose `outcomeSeenBy` hides the outcome from everyone except player 1 | 1 sees the outcome, and 2 and 3 see `Hidden`. This module does not know the action |
| V10 | a new match | All three see that a guess and a Final Answer are available, and that no sub turn is open |
| V11 | position 1 guessed `[7, 9]`, and nobody has responded yet | All three see the guess, that position 1 made it, that nobody has acted, and that 2 must act |
| V12 | V11, and position 2 skipped | All three see that 2 has acted and that 3 must act. The response itself is in no view |
| V13 | V12, and position 3 showed `7` | No sub turn is open. The outcome is in the finished turn, as in V2 |
| V14 | an open sub turn of a made-up main action, where position 2 submitted `x` | All three see that 2 has acted, and `x` is in no view. This module does not know the action |
| V15 | V11 | 2 sees that only `Skip` is allowed, and 1 and 3 see no allowed moves |
| V16 | position 1 guessed `[7, 8]`, and position 2 skipped | 3 sees that `Show 7` and `Show 8` are allowed, and 1 and 2 see no allowed moves |
| V17 | a new match, and V13 | Nobody sees allowed moves: a main action is picked from the available ones |
| V18 | V11, so a sub turn is open. Viewer 2 changes everything in what they got | The match does not change: the open sub turn is a copy too |
| V19 | a match with the seed 123456789: a new one, V11, and V4, where the match is over | The random state is in no view: neither the seed nor the counter |
| V20 | position 1 lost their turn because they were away, and it is position 2's turn | All three see the turn of position 1 with the outcome `Away` and no action |

### 3.4 The match passed in stays as it was

`Then` says what the returned match is. In every case, the match passed in is also compared with how it was before the call: nothing in it is different.

| # | Given | When | Then (the returned match) |
|---|---|---|---|
| U8 | a new match | `matchWithStatus(match, 2, Eliminated)` | Position 2 is `Eliminated`. In the match passed in, everyone is `Active` |
| U9 | a new match | `matchWithPlayedTurn(match, none, none, OutOfTime)` | One turn is kept, by position 1. In the match passed in, there is none |

### 3.5 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | 1 player | `startMatch(1, mainActions, randomState)` | `playerCount >= 2` |
| P3 | 0 players remaining | `outcomeForRemainingPlayers(0)` | `remainingPlayerCount >= 1` |
| P12 | a partition with no Player Sets | `matchSeenBy` | `playerSet is not none` |
| P15 | 1 player | `drawPositions` | `playerCount >= 2` |
| P16 | no main actions | `startMatch(3, [], randomState)` | `mainActions is not empty` |
| P17 | `GuessingResponseAction` in the list, a chained action | `startMatch(3, [GuessingResponseAction], randomState)` | `every kind in mainActions has origin Main` |

## 4. Pseudocode

```
record Player     = { position, status }         # status: Active | Eliminated | Winner
record PlayedTurn = { position, action, move, outcome }
    # position: whose main turn it was
    # action, move: none when the turn was lost
    # outcome: what the kind of that action gives, or why the turn was lost: OutOfTime | Away
record MatchState = { mainActions, players, currentPosition, subTurn, playedTurns, randomState }
    # mainActions: the main ActionKinds of this match
    # currentPosition: whose main turn is played now
    # subTurn: the open SubTurn (see `sub-turn`), or none
    # playedTurns: a PlayedTurn for every finished main turn, in order
    # randomState: where the next random choice comes from. No view has it
record PlayerView = { position, playerSet, globalItemSet, finalAnswerSetSize, players, currentPosition,
                      mainActions, subTurn, allowedMoves, playedTurns, finalAnswerSet }
    # what one player may know of the match
    # mainActions: the available ones
    # subTurn: a SubTurnView, or none
    # allowedMoves: what this player can submit in the open sub turn, or none when they do not have to act in it
    # finalAnswerSet: Hidden until there is a winner
record SubTurnView = { mainAction, mainMove, actedPositions, currentActor }
    # what everyone may know of an open sub turn
    # actedPositions: who has acted, in order. What they submitted is not here
```

### The match

```
function drawPositions(playerCount, randomState):      # a RandomChoice: one for each player, in the order in which they joined
    assert playerCount >= 2
    return randomOrderOf([1, 2, ..., playerCount], randomState)

function startMatch(playerCount, mainActions, randomState):
    assert playerCount >= 2
    assert mainActions is not empty
    assert every kind in mainActions has origin Main
    players = empty list
    for position from 1 to playerCount:
        append Player { position: position, status: Active } to players
    return MatchState { mainActions, players, currentPosition: 1, subTurn: none, playedTurns: empty list, randomState }

function availableMainActions(match):                 # what the current player can pick; a later condition can leave one out
    return match.mainActions

function isMatchOver(match):
    # a match is over exactly when its one Winner exists
    return any player in match.players has status Winner

function outcomeForRemainingPlayers(remainingPlayerCount):    # right after an elimination
    assert remainingPlayerCount >= 1                # precondition: zero remaining players never occurs
    if remainingPlayerCount is equal to 1:
        return Won
    return Undecided

function playerAt(match, position):
    return the player in match.players at position

function currentPlayer(match):
    return playerAt(match, match.currentPosition)

function matchWithStatus(match, position, status):    # the same match, where the player at position has this status
    players = empty list
    for each player in match.players:
        if player.position is equal to position:
            append copy of player with status: status to players
        else:
            append player to players
    return copy of match with players: players

function matchWithPlayedTurn(match, action, move, outcome):    # the same match, with one more finished turn, of the current player
    turn = PlayedTurn { position: match.currentPosition, action, move: copy of move, outcome }
    return copy of match with playedTurns: match.playedTurns followed by [turn]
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
        mainActions: copy of availableMainActions(match),
        subTurn: visibleSubTurn(match.subTurn),
        allowedMoves: allowedMovesSeenBy(match, partition, viewerPosition),
        playedTurns: playedTurnSeenBy(turn, viewerPosition) for each turn in match.playedTurns,
        finalAnswerSet: Hidden
    }
    if isMatchOver(match):
        view.finalAnswerSet = copy of finalAnswerSet.items
    return view

function visibleSubTurn(subTurn):                # the same for every player
    if subTurn is none:
        return none
    return SubTurnView {
        mainAction: copy of subTurn.mainAction,
        mainMove: copy of subTurn.mainMove,
        actedPositions: position of each of subTurn.moves,
        currentActor: currentActor(subTurn)
    }

function allowedMovesSeenBy(match, partition, viewerPosition):    # only for the player who must act in the sub turn
    if match.subTurn is none or currentActor(match.subTurn) is not equal to viewerPosition:
        return none
    return copy of allowedChainedMoves(match.subTurn, partition)

function playedTurnSeenBy(turn, viewerPosition):
    seen = copy of turn
    if turn.action is not none:                  # everyone sees a lost turn
        seen.outcome = turn.action.kind.outcomeSeenBy(seen.outcome, viewerPosition)    # of the copy, never of the match
    return seen
```

Notes:

- `randomOrderOf` comes from `randomness`, `findSubset` comes from `item-collection`, and `currentActor` and `allowedChainedMoves` come from `sub-turn`. `outcomeSeenBy` belongs to the kind of each main action (see `action`).
- A `PlayerView` holds only copies, so nobody can change the match through it.
- `currentPosition` is also who is guessing while a sub turn is open, because the main turn waits. When the match is over, it stays on the last player who had a turn.
- The automatic win of the last player is not a turn, so it is not in `playedTurns`. The statuses show it.
- The match-over check is the only place that ends the match.
- `outcomeForRemainingPlayers` runs right after each elimination. When the count reaches 1, that player wins before any further turn, so the count never reaches 0.
