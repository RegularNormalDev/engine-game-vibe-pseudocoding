# Game Session: pseudocode

## 1. Responsibility

Play one game for a client: start it from the settings, keep its state, apply the moves of the players and the time limits, let the bots play, and give each player only their own view.

## 2. Domain rules

### The only part with state

- The rules of the game are pure functions, and they are in the other modules. This one is the shell around them: it keeps the match, and replaces it with the one that a rule returns.
- A `GameSession` holds one game. To play another one, the client starts another session.
- A client uses the Engine only through this module, after choosing the settings (see `game-settings`).
- This module names no action and no turn type. It gets both from the settings, so a new one needs no change here.
- The current time is passed in with each call. Nothing else comes from outside, apart from the settings, the seed and the moves. So a game can be repeated: the same settings, the same seed and the same calls, at the same times, always give the same game.
- The client only gets copies, so it cannot change the game by accident. Protection against hacking is out of scope for now.

### Starting

- If the settings are invalid, there is no session. The client gets the reason.
- The client gives a seed, and all the random choices of the game follow from it: the items, the positions, the moves of the bots, and the moves that the Engine makes for a player (see `randomness`). If it is not a seed, there is no session either.
- The client takes the seed from the secure random source of its platform, and keeps it secret. The session only uses it to start, and then the match keeps the random state, which has the seed in it.
- The items are distributed, and each player gets a position: a random one, or the one that the client chose. Only the session knows who sits where, because the rules only see positions.
- If a bot is the first who must act, it acts at once.
- A session keeps its own copy of the settings, so a later change of the client's one does nothing.

### Sending a move

- A player is known only by their ID. An ID that is not in the game gets a reason, and nothing changes.
- A valid move gives back the new view of the player who sent it. The other players ask for their own.
- An invalid move gives back the reason, and the match stays as it was. That includes a move of a player who does not have to act now.
- An invalid move uses up no random numbers, because the match keeps the random state. So nobody can change what a bot will do by sending invalid moves.
- An invalid move is any error that is an `InvalidMove` (see `action`). So it also works with an action that the client added.
- Any other error is a mistake in the code of an action. It is not caught here, and the match stays as it was before that move.
- When the game is over, no move is accepted. The views are still there.

### Time limits

- They are optional, and part of the settings: one for the main turn and one for each response.
- The session has no timer of its own. Every call that a player makes, a move or a view, first checks whether the time of whoever must act has ended. If it has, the rules say what happens (see `turn`).
- So asking for a view can also change the match. The view says when the time ends, so the client knows when to call.
- A move that arrives at the moment when the time ends, or later, is too late.
- The next player gets their full time from the call that noticed it. So nobody loses a turn before it could be seen, and one call applies one time limit at most.
- An invalid move does not start the time again.

### Views

- A player sees what `match` says they may know, who must act now, until when, and whether the game is over.
- A player who must respond also sees which moves are allowed (see `match`).
- No view has the seed or the random state, not even when the game is over. With them, a player could work out every set.
- They see positions, and never the ID of another player. The client can ask for the position of an ID.
- When the game is over, every player of the client sees all the sets, if the settings say so. If not, they only see the Final Answer Set, and only when somebody won.

### Bots

- A game has the bots that the client chose, or none. Without bots, every player sends their own moves.
- A bot plays every position that has no player of the client. It acts at once: right after a move, or right after a time limit that ended. So whoever must act is always a player of the client, until the game is over.
- If all the players of the client are eliminated, the bots finish the match in that same call.
- `bot` picks the moves, and they are submitted like the ones of any player.

### Going on from a copy

- A session has everything that the game needs to go on, also what decides the next random choices. So a copy of it goes on exactly like the original, if it gets the same calls at the same times.
- That is what a saved game will need. Writing a session down is not here yet, because its actions and its turn type have functions, which cannot be written down.
- A session has every set and the random state, and so the seed too. So it is only for the client, and never for a player.

### When the game is over

- As soon as somebody wins, or after the last main turn if the game has a limit of main turns (see `game-settings`).
- With a limit, a game can end without a winner. The main turn that is being played always finishes, with all its responses.

### What is still to review

| Rule | Where | Still to review |
|---|---|---|
| When the time starts again | `replaceMatch` | Every accepted move starts it. In "we go", several players act at the same time, so a move of one of them must not give more time to the others |

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into two kinds, tested differently:

- **Results (S, M, V, T, G, B, C):** the client gets a session, a view or a position, and the session goes on as the rules say.
- **Invalid input (I):** the client gets `Invalid` with a reason, and the match stays as it was.
- **Precondition failures:** none here. A client can send anything, so everything unexpected is an invalid input.

Unless stated otherwise, the settings are `completeGame([a, b, c])` with `globalSize: 10`, and the seed is `AlwaysLowest`, one of the two fixed ones (see `randomness`). So the Final Answer Set is `[1, 2]`, and:

| ID | Position | Player Set |
|---|---|---|
| `a` | 1 | `[3, 4]` |
| `b` | 2 | `[5, 6]` |
| `c` | 3 | `[7, 8]` |

The session starts at time 100, and every call is at 100 unless a case says another time. "Sends" means `sendMove`, and "asks" means `viewFor`. When a case has several calls, they are made on the same session, in that order.

### 3.1 Results

**Starting**

| # | Given | When | Then |
|---|---|---|---|
| S1 | the settings | `startGameSession`, and each player asks | Each one sees their own position and Player Set. Everyone is `Active`, 1 must act, there is no time limit, and the game is not over |
| S2 | the seed `AlwaysHighest` | `startGameSession` | `a` is at position 3, `b` at 1 and `c` at 2, as in O2 of `match`. So `b` plays first |
| S3 | a session, and then the client changes its own settings | each player asks | Nothing is different: the session has its own copy |
| S4 | a session | `positionOfPlayer` for `a`, `b`, `c` and `z` | 1, 2, 3 and `none` |
| S5 | the settings with `chosenPositions: [2, 3, 1]` | `startGameSession` | `a` is at position 2, `b` at 3 and `c` at 1. So `c` plays first |
| S6 | the seed 5, twice | `startGameSession` | The Final Answer Set is `[4, 9]`. `a` is at 2 with `[2, 6]`, `b` is at 1 with `[7, 8]`, and `c` is at 3 with `[5, 1]`. Both sessions are the same, and so they are in every language |
| S7 | the seeds 1 to 200 | `startGameSession` for each | The sets are different in all 200, and all 6 orders of the players come up |

**Moves**

| # | Given | When | Then |
|---|---|---|---|
| M1 | a new session | `a` guesses `[7, 9]` | `a` gets their new view: a sub turn is open, and 2 must act |
| M2 | M1 | `b` sends `Skip`, and `c` sends `Show 7` | `b` gets a view where 3 must act. `c` gets one where the turn is finished, and 2 must act on the next main turn |
| M3 | a new session | `a` gives the Final Answer `[1, 2]` | The game is over and position 1 is the `Winner`. Everyone sees the Final Answer Set, and nobody must act |
| M4 | a new session | `a` gives the incorrect Final Answer `[1, 3]`, and `b` gives `[1, 4]` | Position 3 is the `Winner`, the last player left. The game is over |
| M5 | the settings with a made-up main action, `Ask`, added; it requires the made-up `Reply` | `a` does `Ask`, and `b` and `c` send their replies | It works like any other action, and the outcome is in the finished turn. Nothing in this module changed |
| M6 | two sessions with the seed 5 and `botCount: 2`, where `a` is the only player of the client. In one of them, `a` first sends the invalid guesses `[]` and `[3, 99]` | `a` guesses `[1, 2]` in both | Both views are the same: the invalid guesses did not change what the bots do |

**Views**

| # | Given | When | Then |
|---|---|---|---|
| V1 | M1 | `b` asks | They see the guess `[7, 9]` by position 1, and that they must act: they know what to respond to, and that only `Skip` is allowed |
| V2 | M1, and `b` sent `Skip` | `c` asks | They see that 2 has acted and that 3 must act, but not what 2 sent |
| V3 | M2 | `a`, `b` and `c` ask | `a` and `c` see that `7` was shown, and `b` sees `Hidden`. The sets are `Hidden` for all three |
| V4 | any session, also one with an open sub turn, such as M1 | a player changes everything in the view that they got | The game does not change |
| V5 | M3 | each player asks | The sets are still `Hidden`: in the complete game, nobody ever sees the Player Set of another player |
| V6 | M3 with `showSetsAtEnd: true` | each player asks, before and after the game is over | Before, the sets are `Hidden`. After, all three see every set |
| V7 | the seed 123456789 and `showSetsAtEnd: true`: a new session, one with an open sub turn, and one where the game is over | each player asks | The seed and the counter are in no view |

**Time limits**

The settings have a time limit of 30 for the main turn and 10 for a response.

| # | Given | When | Then |
|---|---|---|---|
| T1 | a new session | `a` asks at 129 | 1 must act, and their time ends at 130 |
| T2 | a new session | `b` asks at 130 | Position 1 lost their turn, and everyone sees it. 2 must act until 160 |
| T3 | a new session | `a` guesses `[7, 9]` at 135 | `Invalid`: this player does not have to act now. The guess came too late: position 1 lost their turn, and 2 must act until 165 |
| T4 | a new session | `a` guesses `[]` at 110, and asks at 111 | The first call gets a reason. The time still ends at 130 |
| T5 | a new session | `a` guesses `[7, 9]` at 129 | It is in time. 2 must respond until 139 |
| T6 | a new session | nobody calls until `a` asks at 500 | Only position 1 lost their turn, and 2 must act until 530 |
| T7 | `a` guessed `[5, 9]` at 100, so 2 must respond | `a` asks at 110 | The Engine showed `5` for position 2, and the main turn is finished. 2 must act on the next one until 140 |
| T8 | the settings with no time limit | `a` asks at 1000000 | 1 must still act |
| T9 | M3, so the game is over | `a` asks at 1000000 | Nothing changes, and no time is running |

**One main turn, against a bot**

The settings are `Guess1` of `game-settings`: only a guess, 1 bot, 1 main turn, `a` at position 1, and every set is shown at the end. There are 3 items: the Final Answer Set is `[1]`, position 1 holds `[2]` and position 2 holds `[3]`. A case says which blocks are different.

| # | Given | When | Then |
|---|---|---|---|
| G1 | the settings | `startGameSession` | `a` is at position 1 and must act |
| G2 | G1 | `a` guesses `[3]` | The bot shows `3` at once, and the game is over. `a` sees every set |
| G3 | G1 | `a` guesses `[1]` | The bot skips, and the game is over. Nobody is the `Winner` |
| G4 | `chosenPositions: [2]` | `startGameSession` | `a` is at position 2. The bot has already guessed `[1]`, and `a` must respond. They see that only `Skip` is allowed |
| G5 | G4 | `a` sends `Skip` | The game is over, and `a` sees every set |
| G6 | the same as G4 and with the same sets, but with the seed 20 | `a` sends `Show 3` | The bot guessed `[3]`, so it is accepted, and the game is over |
| G7 | only the Final Answer | `a` gives `[1]` | It `Won`, and the game is over |
| G8 | only the Final Answer, and `botCount: 3` | `a` gives `[3]` | It `Lost`, and the game is over after this turn, with no `Winner` |
| G9 | `chosenPositions: [2]` and `botCount: 3` | `a` sends `Skip` | The bots at 3 and 4 skip too, and the game is over |
| G10 | only the made-up `Ask`, with `a` at position 1, and then at position 2 | `a` does `Ask`, or replies to it | The bot does the rest, and the game is over. This is how a client tests a new action |
| G11 | G4 with a time limit of 10 | `a` asks at 110 | The Engine skipped for `a`, and the game is over |
| G12 | G3 with `showSetsAtEnd: false` | `a` asks | The sets and the Final Answer Set are `Hidden`: the game is over, but nobody won |
| G13 | only the Final Answer, and `chosenPositions: [2]` | `startGameSession` | The bot at 1 gave `[1]` and won, so the game is over before `a` could act |

**Bots in longer games**

The settings are `completeGame([a])` with `botCount: 2` and `globalSize: 10`, so the sets and positions are the ones of the table above, with bots at positions 2 and 3. A case says which blocks are different.

| # | Given | When | Then |
|---|---|---|---|
| B1 | the settings | `a` guesses `[9, 10]` | The bots skip. Then the bot at 2 gives the Final Answer `[1, 2]` and is the `Winner`, all in the same call |
| B2 | the settings | `a` gives the incorrect Final Answer `[1, 3]` | `a` is `Eliminated`, and the bots finish the match at once. `a` can still ask for a view |
| B3 | `mainTurnLimit: 2`, and only `GuessAction` and `Ask` | `a` guesses `[9, 10]`, and then sends `Skip` | After the guess, the bot at 2 guesses `[1, 2]`, and `a` must respond last. After their `Skip`, 2 main turns are finished, and the game is over |
| B4 | `mainTurnLimit: 6` | `a` gives the Final Answer `[1, 2]` | The game is over after 1 main turn, because somebody won |
| B5 | `playerIds: [a, b]`, `botCount: 1`, `chosenPositions: [3, 1]`, and only `GuessAction`, with `mainTurnLimit: 3` | `b` guesses `[9, 10]` | The bot at 2 skips at once, and `a` must respond. The bot never waits, and never plays for `a` or `b` |
| B6 | the settings with `botCount: 3` and `globalSize: none`; 200 games, with the seeds 1 to 200 | `a` only guesses, and sends an allowed response | Every game ends with exactly one `Winner` |
| B7 | B6 with only the Final Answer, where `a` gives a random one | 200 games | Every game ends with exactly one `Winner`, after 4 main turns at most |
| B8 | B6 with `mainTurnLimit: 5` | 200 games | Every game is over after 5 main turns, or before with a `Winner` |
| B9 | the settings with a time limit of 10, only `GuessAction`, and `mainTurnLimit: 4` | `a` asks at 110 | `a` lost their turn. The bot at 2 guessed `[1, 2]` and the bot at 3 skipped, so `a` must respond until 120 |

**Going on from a copy**

The settings are `completeGame([a, b])` with `botCount: 2`, and a time limit of 30 for the main turn and 10 for a response. There are 150 games, with the seeds 1 to 150. In each one, the session is copied after a few calls.

| # | Given | When | Then |
|---|---|---|---|
| C1 | a session and its copy | both get the same calls until the game is over, and sometimes the time runs out | Every answer is the same in both, and so are the two matches at the end: the bots and the Engine choose the same |
| C2 | a session and its copy | only the copy gets calls | The original does not change |
| C3 | a session and its copy, with another random state in the copy | both get the same calls until the game is over | Most of the 150 games are different: what comes next does follow from the random state |

### 3.2 Invalid input

In every case, the match is also compared with how it was before the call: nothing in it is different.

| # | Given | When | Then |
|---|---|---|---|
| I1 | settings with 1 player and no bots | `startGameSession` | `Invalid`: at least 2 players are needed. There is no session |
| I2 | a new session | `b` guesses `[7, 9]` | `Invalid`: this player does not have to act now |
| I3 | a new session | `a` guesses `[3, 99]` | `Invalid`: item is not in the global item set. `a` can try again |
| I4 | M1 | `b` sends `Show 7` | `Invalid`: no matching item: the response must be Skip |
| I5 | a new session | `z` sends a guess, and `z` asks | `Invalid`: this player is not in the game, both times |
| I6 | M3, and G2 | `b` and `a` in M3, and `a` in G2, send another move | `Invalid`: this game is over |
| I7 | M5, and `Reply` raises its own error, `InvalidReply`, which is an `InvalidMove` | `b` sends a reply that is not allowed | `Invalid`, with the reason that `Reply` gives |
| I8 | M5, and `Ask` has a mistake: it raises an error that is not an `InvalidMove` | `a` does `Ask` | The error is not caught, so the client sees the mistake |
| I9 | the whole number 5, a text of 63 characters, one with capital letters, and `none`, each one as the seed | `startGameSession` for each | `Invalid`: the seed must be a text of 64 characters, each one from 0 to 9 or from a to f. There is no session |

## 4. Pseudocode

```
record Seat        = { playerId, position }
record GameSession = { settings, partition, match, seats, actingSince }
    # seats: a Seat for each player of the client. The position of a bot has none
    # actingSince: when the time of whoever must act now started
    # match: the latest MatchState (see `match`). The random state is in it
record SessionView = { player, positionsToAct, timeEndsAt, isGameOver, partition }
    # player: the PlayerView of this player (see `match`)
    # positionsToAct: who must act now. Empty when the game is over
    # timeEndsAt: when their time ends, or none
    # partition: every set of items, when the game is over and the settings show them. Hidden otherwise
```

### What a client calls

These functions change the session. No other function of the Engine changes what it receives.

```
function startGameSession(settings, now, seed):                # a GameSession, or Invalid with a reason
    verdict = validateGameSettings(settings)
    if verdict is Invalid:
        return verdict
    verdict = validateSeed(seed)
    if verdict is Invalid:
        return verdict

    ownSettings = copy of settings                             # a later change of the client's settings does nothing
    sizes = setSizesOf(ownSettings)
    items = distributeItems(sizes, firstRandomState(seed))
    seats = drawSeats(ownSettings, items.randomState)
    session = GameSession {
        settings: ownSettings,
        partition: items.chosen,
        match: startMatch(sizes.playerCount, ownSettings.mainActions, seats.randomState),
        seats: seats.chosen,
        actingSince: now
    }
    playForBots(session, now)
    return session

function sendMove(session, playerId, move, now):               # the new SessionView of this player, or Invalid with a reason
    position = positionOfPlayer(session, playerId)
    if position is none:
        return Invalid "this player is not in the game"

    applyTime(session, now)
    if isGameOver(session):
        return Invalid "this game is over"

    turnType = session.settings.turnType
    try:
        nextMatch = submitMove(turnType, session.match, session.partition, position, copy of move)
    catch InvalidMove as error:                                # any other error is not caught
        return Invalid error.reason

    replaceMatch(session, nextMatch, now)
    playForBots(session, now)
    return sessionSeenBy(session, position)

function viewFor(session, playerId, now):                      # the SessionView of this player, or Invalid with a reason
    position = positionOfPlayer(session, playerId)
    if position is none:
        return Invalid "this player is not in the game"

    applyTime(session, now)
    return sessionSeenBy(session, position)
```

### What changes the session inside

```
function replaceMatch(session, match, now):                    # the only place where the match is replaced
    session.match = match
    session.actingSince = now

function applyTime(session, now):                              # does nothing while the time is still running
    endsAt = timeEndsAt(session)
    if endsAt is none or now < endsAt:
        return
    nextMatch = runOutOfTime(session.settings.turnType, session.match, session.partition)
    replaceMatch(session, nextMatch, now)
    playForBots(session, now)

function playForBots(session, now):                            # until a player of the client must act, or the game is over
    while an entry of positionsToActIn(session) has no Seat in session.seats:
        position = the first of those entries
        move = botMove(session.match, session.partition)
        afterChoice = copy of session.match with randomState: move.randomState
        nextMatch = submitMove(session.settings.turnType, afterChoice, session.partition, position, move.chosen)
        replaceMatch(session, nextMatch, now)
```

### What only reads

```
function drawSeats(settings, randomState):                     # a RandomChoice of the seats
    positions = RandomChoice { chosen: settings.chosenPositions, randomState }
    if settings.chosenPositions is none:
        positions = drawPositions(setSizesOf(settings).playerCount, randomState)    # the ones left over are for the bots
    seats = empty list
    for index from 0 to size(settings.playerIds) - 1:
        append Seat { playerId: settings.playerIds[index], position: positions.chosen[index] } to seats
    return RandomChoice { chosen: seats, randomState: positions.randomState }

function positionOfPlayer(session, playerId):                  # none when this player is not in the game
    return position of the Seat in session.seats with this playerId, or none

function isGameOver(session):
    if isMatchOver(session.match):
        return true
    limit = session.settings.mainTurnLimit
    return limit is not none and size(session.match.playedTurns) >= limit

function positionsToActIn(session):                            # who must act now
    if isGameOver(session):
        return empty list                                      # a game with a limit can be over before its match is
    return positionsToAct(session.settings.turnType, session.match)

function timeEndsAt(session):                                  # none when no time is running
    if isGameOver(session):
        return none
    limit = currentTimeLimit(session.match, session.settings.timeLimits)
    if limit is none:
        return none
    return session.actingSince + limit

function sessionSeenBy(session, position):
    view = SessionView {
        player: matchSeenBy(session.match, session.partition, position),
        positionsToAct: positionsToActIn(session),
        timeEndsAt: timeEndsAt(session),
        isGameOver: isGameOver(session),
        partition: Hidden
    }
    if view.isGameOver and session.settings.showSetsAtEnd:
        view.partition = copy of session.partition
    return view
```

Notes:

- `validateGameSettings` and `setSizesOf` come from `game-settings`, `validateSeed`, `firstRandomState` and `RandomChoice` come from `randomness`, and `distributeItems` comes from `item-distribution`. `positionsToAct`, `submitMove`, `runOutOfTime` and `currentTimeLimit` come from `turn`, and `botMove` comes from `bot`.
- `drawPositions`, `startMatch`, `isMatchOver` and `matchSeenBy` come from `match`, and `InvalidMove` comes from `action`.
- `startGameSession` changes nothing that it receives. It only builds a new session, so the same settings, time and seed always give the same one.
- The match is only replaced after a rule has returned a new one. So when an error is raised, the old match is still there, complete.
- `playForBots` ends when a player of the client must act, or when the game is over. Without a limit of main turns, a bot gives a Final Answer sooner or later, so the match ends. With the seed `AlwaysHighest` it never does, so such a test needs a limit of main turns.
- If the random move of an action is not one that it accepts, the error is not caught in `playForBots`. It is a mistake in that action.
- The client chooses the unit of time, such as seconds. The current time and the time limits must use the same one.
