# Game Session: pseudocode

## 1. Responsibility

Play one game for a client: start it from the settings, keep its state, apply the moves of the players and the time limits, let the bots play, pause it, save it and bring it back, and give each player only their own view.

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
- The session has no timer of its own. A move, a view, a `tick`, a pause and a save first check whether the time of whoever must act has ended. If it has, the rules say what happens (see `turn`).
- So asking for a view can also change the match. The view says when the time ends, so the client knows when to call.
- `tick` does only this check, for no player. So a client can apply the time limits with its own timer, also when no player asks for anything. It says whether the session changed. If it did, the client asks for the views again.
- How often to call is up to the client. A late call is fine.
- A move that arrives at the moment when the time ends, or later, is too late.
- The next player gets their full time from the call that noticed it. So nobody loses a turn before it could be seen, and one call applies one time limit at most.
- An invalid move does not start the time again.
- Only one time ever runs: the one of whoever must act now (see `turn`). So the session keeps one remaining time, and when it started to count.
- If the current time of a call is earlier than the one of the call before, nobody gets more time than they had.

### Pausing

- `pause` stops the time of whoever must act now, and the session keeps their remaining time. If that time has already ended, it is applied first, as in any other call. Then the game pauses with the full time of the next player.
- While a game is paused, no move is accepted. It is an invalid move like any other, so it uses up nothing. No time limit ends, `tick` does nothing, and no bot plays.
- The views are still there. They say that the game is paused, who must act when it goes on, and their remaining time.
- `resume` goes on from the remaining time, and never from the full time limit. So a player cannot get more time by pausing, or by saving the game and restoring it. The next player gets their full time, as always.
- A game that is already paused cannot be paused again, and a game that is not paused cannot be resumed. A game that is over can be neither. The client gets the reason, and nothing changes.
- Who may pause, how often and for how long is up to the client. The Engine does not know who asks for it. During a pause the players can still look at their views and think, so a client may want to limit it.
- A game with no time limit can be paused too. Then there is no remaining time.

### Saving a game

- `exportSession` gives a `Snapshot`: the data of the whole session, which the client can write down (see `snapshot`). It applies the time first, if the game is not paused, so a remaining time is always more than 0.
- The session itself goes on as before. Saving a game does not pause it or end it.
- `restoreSession` gives a new session from a snapshot and a registry. An unfinished game comes back paused, also if it was running when it was saved, because the players may need some time to come back. So it does not need the current time. The client calls `resume` when everybody is ready.
- A finished game comes back finished: it is over, and not paused. The views are still there.
- If something in the snapshot cannot be used, there is no session, and the client gets the reason. `snapshot` says what is checked. This module adds one rule: the remaining time must fit the time limit of whoever must act now. It is more than 0 and not more than the limit, or `none` when there is no limit or the game is over.
- The Engine cannot tell how old a snapshot is. An older one takes the game back to that moment, with the same random choices ahead. So the client keeps only the last one, and does not let a player choose.

### Views

- A player sees what `match` says they may know, who must act now, until when, whether the game is paused, and whether it is over.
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
- A snapshot is such a copy, with names instead of functions. So a game that comes back goes on exactly like the original too.
- A session has every set and the random state, and so the seed too. So it is only for the client, and never for a player.

### When the game is over

- As soon as somebody wins, or after the last main turn if the game has a limit of main turns (see `game-settings`).
- With a limit, a game can end without a winner. The main turn that is being played always finishes, with all its responses.

### What is still to review

| Rule | Where | Still to review |
|---|---|---|
| When the time starts again | `replaceMatch` | Every accepted move starts it. In "we go", several players act at the same time, so a move of one of them must not give more time to the others. Each of them will need their own remaining time |

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into two kinds, tested differently:

- **Results (S, M, V, T, K, R, G, B, C, E):** the client gets a session, a view, a position, a snapshot, `Valid`, or yes or no, and the session goes on as the rules say.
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

**Tick**

The settings have the same time limits as above: 30 and 10.

| # | Given | When | Then |
|---|---|---|---|
| K1 | a new session | `tick` at 129 | false: nothing changed |
| K2 | a new session | `tick` at 130, and again at 130 | true, and then false. Position 1 lost their turn, and 2 must act until 160, as in T2 |
| K3 | a new session | nobody calls until `tick` at 500 | true. Only position 1 lost their turn, and 2 must act until 530, as in T6 |
| K4 | `a` guessed `[5, 9]` at 100, so 2 must respond | `tick` at 110 | true. The Engine showed `5` for position 2, as in T7 |
| K5 | the settings of B9 | `tick` at 110, and `a` asks at 110 | true. The bots play in this same call, and `a` sees the same as in B9 |
| K6 | the settings with no time limit; M3, so the game is over; and R1, so it is paused | `tick` at 1000000 for each | false, three times |

**Pause and resume**

The settings have the same time limits: 30 and 10. `Valid` means that the call was accepted.

| # | Given | When | Then |
|---|---|---|---|
| R1 | a new session | `pause` at 110, and `a` asks at 1000 | `Valid`. The game is paused, 1 must act, and their remaining time is 20. The view has no moment when the time ends |
| R2 | R1 | `resume` at 1000, and `a` asks at 1019 | `Valid`. 1 must act until 1020: they get the 20 that were left, and not 30. The view has no remaining time, because the game is not paused |
| R3 | R2 | `a` asks at 1020 | Position 1 lost their turn. 2 must act until 1050, with their full time |
| R4 | `a` guessed `[7, 9]` at 125 | `pause` at 129, and `resume` at 200 | 2 must respond until 206: only the time of the response was running |
| R5 | R4 | `b` sends `Skip` at 201 | 3 must respond until 211, with their full time |
| R6 | a new session | `pause` at 110, `resume` at 200, `pause` at 205, and `resume` at 300 | 1 must act until 315: more pauses never give more time |
| R7 | a new session | `pause` at 130 | `Valid`. The time had ended, so position 1 lost their turn. 2 must act, and their remaining time is 30 |
| R8 | a new session | `pause` at 95, earlier than the start | `Valid`. The remaining time is 30, and not 35 |
| R9 | the settings with no time limit | `pause` at 110, `a` asks, and `resume` at 1000 | The game is paused with no remaining time. After `resume`, 1 must act with no time limit |
| R10 | M1 | `pause` at 100, and `b` asks | They still see the guess `[7, 9]`, that they must respond, and that only `Skip` is allowed |
| R11 | two sessions of M6. One of them is paused, `a` guesses `[1, 2]`, and it is resumed | `a` guesses `[1, 2]` in both | Both views are the same: the move during the pause was refused, and used up nothing |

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

**Saving a game and bringing it back**

The settings have the time limits 30 and 10. "Saves" means `exportSession`, and "comes back" means `restoreSession` with that snapshot and `engineRegistry()`.

| # | Given | When | Then |
|---|---|---|---|
| E1 | a new session | it is saved at 110 and comes back, and then `resume` at 500 | It comes back paused, with a remaining time of 20 and the same sets and positions. After `resume`, 1 must act until 520 |
| E2 | E1 | `a` asks at 129 in the first session | The first session was not paused: 1 must act until 130 |
| E3 | R1 | it is saved at 1000 | The same snapshot as in E1: the time was stopped, so its remaining time is still 20 |
| E4 | a new session | it is saved at 130 | The time had ended, so position 1 lost their turn first, as with a view. The remaining time is 30, the one of position 2 |
| E5 | M3, so the game is over | it is saved and comes back, and each player asks | The game is over, and not paused. Everyone sees the Final Answer Set. The snapshot has no remaining time |
| E6 | G3, so the game is over with no `Winner` | it is saved and comes back, and `a` asks | The game is over, and not paused. `a` sees every set |
| E7 | M1 | it is saved at 104 and comes back, `resume` at 500, `b` sends `Skip` and `c` sends `Show 7` | 2 had 6 left. Then it goes on as in M2: an open sub turn comes back too |
| E8 | M5, and a registry with `Ask` added | after `a` did `Ask`, it is saved and comes back, `resume`, and `b` and `c` send their replies | It goes on as in M5: an action of the client comes back too |
| E9 | the 150 games of C1. Instead of a copy, each session is saved, the snapshot is written down as text and read again, and it comes back with `resume` at that same time | both sessions get the same calls until the game is over | Every answer is the same in both, and so are the two matches at the end |
| E10 | the 150 snapshots of E9 | each one comes back, and is saved again | Exactly the same snapshot, every time |
| E11 | one snapshot that comes back twice | only one of the two sessions gets calls | The other session does not change, and neither does the snapshot |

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
| I10 | R1 | `a` guesses `[7, 9]`, and then `[]`, and `z` guesses | `Invalid`: this game is paused, two times, and then: this player is not in the game |
| I11 | R1 | `pause` at 120 | `Invalid`: this game is already paused. The remaining time is still 20 |
| I12 | a new session with the time limits 30 and 10 | `resume` at 110 | `Invalid`: this game is not paused. The time still ends at 130 |
| I13 | M3; and E5, so it came back | `pause` and `resume` for each | `Invalid`: this game is over, every time |
| I14 | `Guess1` with a time limit of 10 | `pause` at 110 | `Invalid`: this game is over. The time had ended, and with it the only main turn |
| I15 | the snapshot of E1, with the remaining times 0, -5, 31 and `none` | it comes back | `Invalid`: the remaining time does not fit the time limit, every time. There is no session |
| I16 | the snapshots of E5 and of a new session with no time limit, both with a remaining time of 5 | they come back | `Invalid`, with the same reason as in I15 |
| I17 | a snapshot that `validateSnapshot` refuses, such as one with the version 2, or the one of E8 with `engineRegistry()` | it comes back | `Invalid`, with that reason. There is no session |

## 4. Pseudocode

```
record Seat        = { playerId, position }
record GameSession = { settings, partition, match, seats, isPaused, remainingTime, actingSince }
    # seats: a Seat for each player of the client. The position of a bot has none
    # remainingTime: how much time whoever must act now had at actingSince. None with no time limit, or when the game is over
    # actingSince: when that time started to count, or started again after a pause. Not used while the game is paused
    # match: the latest MatchState (see `match`). The random state is in it
record SessionView = { player, positionsToAct, timeEndsAt, isPaused, remainingTime, isGameOver, partition }
    # player: the PlayerView of this player (see `match`)
    # positionsToAct: who must act now, or when a paused game goes on. Empty when the game is over
    # timeEndsAt: when their time ends. None with no time limit, or while the game is paused
    # remainingTime: only while the game is paused, and only with a time limit. None otherwise
    # partition: every set of items, when the game is over and the settings show them. Hidden otherwise
```

### What a client calls

These functions, and the ones that pause and save a game, change the session. No other function of the Engine changes what it receives.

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
    match = startMatch(sizes.playerCount, ownSettings.mainActions, seats.randomState)
    session = GameSession {
        settings: ownSettings,
        partition: items.chosen,
        match: match,
        seats: seats.chosen,
        isPaused: false,
        remainingTime: currentTimeLimit(match, ownSettings.timeLimits),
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
    if session.isPaused:
        return Invalid "this game is paused"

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

function tick(session, now):                                   # true when the session changed
    return applyTime(session, now)
```

### Pausing a game

```
function pause(session, now):                                  # Valid, or Invalid with a reason
    applyTime(session, now)                                    # so there is always some time left
    if isGameOver(session):
        return Invalid "this game is over"
    if session.isPaused:
        return Invalid "this game is already paused"

    session.remainingTime = remainingTimeAt(session, now)
    session.isPaused = true
    return Valid

function resume(session, now):                                 # Valid, or Invalid with a reason
    if isGameOver(session):
        return Invalid "this game is over"
    if session.isPaused is false:
        return Invalid "this game is not paused"

    session.isPaused = false
    session.actingSince = now                                  # the remaining time counts from here
    playForBots(session, now)
    return Valid
```

### Saving a game

```
function exportSession(session, now):                          # a Snapshot. The session goes on
    applyTime(session, now)                                    # does nothing while the game is paused
    return snapshotOf(session, remainingTimeAt(session, now))

function restoreSession(snapshot, registry):                   # a new GameSession, or Invalid with a reason
    verdict = validateSnapshot(snapshot, registry)
    if verdict is Invalid:
        return verdict

    session = GameSession {
        settings: settingsWithKinds(snapshot.settings, registry),
        partition: copy of snapshot.partition,
        match: matchWithKinds(snapshot.match, registry),
        seats: copy of snapshot.seats,
        isPaused: true,
        remainingTime: snapshot.remainingTime,
        actingSince: none                                      # resume sets it
    }
    if isGameOver(session):
        session.isPaused = false                               # there is nothing to resume
    verdict = validateRemainingTime(session)
    if verdict is Invalid:
        return verdict
    return session
```

### What changes the session inside

```
function replaceMatch(session, match, now):                    # the only place where the match is replaced
    session.match = match
    session.remainingTime = timeLimitNow(session)              # the full time of whoever must act next
    session.actingSince = now

function applyTime(session, now):                              # true when a time limit had ended. If not, nothing changes
    endsAt = timeEndsAt(session)
    if endsAt is none or now < endsAt:
        return false
    nextMatch = runOutOfTime(session.settings.turnType, session.match, session.partition)
    replaceMatch(session, nextMatch, now)
    playForBots(session, now)
    return true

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

function timeLimitNow(session):                                # of whoever must act now. None with no limit, or when the game is over
    if isGameOver(session):
        return none
    return currentTimeLimit(session.match, session.settings.timeLimits)

function timeEndsAt(session):                                  # none when no time is running
    if session.isPaused or session.remainingTime is none:
        return none
    return session.actingSince + session.remainingTime

function remainingTimeAt(session, now):                        # of whoever must act now, or none
    endsAt = timeEndsAt(session)
    if endsAt is none:
        return session.remainingTime                           # it is stopped, or there is none
    return the smaller of endsAt - now and session.remainingTime    # never more than before, also if now is too early

function validateRemainingTime(session):                       # of a session that comes back
    limit = timeLimitNow(session)
    if limit is none and session.remainingTime is none:
        return Valid
    if limit is not none and session.remainingTime is a number more than 0 and not more than limit:
        return Valid
    return Invalid "the remaining time does not fit the time limit"

function sessionSeenBy(session, position):
    view = SessionView {
        player: matchSeenBy(session.match, session.partition, position),
        positionsToAct: positionsToActIn(session),
        timeEndsAt: timeEndsAt(session),
        isPaused: session.isPaused,
        remainingTime: none,
        isGameOver: isGameOver(session),
        partition: Hidden
    }
    if session.isPaused:
        view.remainingTime = session.remainingTime
    if view.isGameOver and session.settings.showSetsAtEnd:
        view.partition = copy of session.partition
    return view
```

Notes:

- `validateGameSettings` and `setSizesOf` come from `game-settings`, `validateSeed`, `firstRandomState` and `RandomChoice` come from `randomness`, and `distributeItems` comes from `item-distribution`. `positionsToAct`, `submitMove`, `runOutOfTime` and `currentTimeLimit` come from `turn`, and `botMove` comes from `bot`.
- `drawPositions`, `startMatch`, `isMatchOver` and `matchSeenBy` come from `match`, and `InvalidMove` comes from `action`.
- `snapshotOf`, `validateSnapshot`, `settingsWithKinds` and `matchWithKinds` come from `snapshot`.
- `startGameSession` changes nothing that it receives. It only builds a new session, so the same settings, time and seed always give the same one.
- `restoreSession` changes nothing that it receives either. The session that it builds is new, and shares nothing with the snapshot.
- The match does not say that a game is paused. Only the session knows, so no rule has to know about it.
- While a game is paused, `timeEndsAt` is `none`, so `applyTime` does nothing. No move is accepted either, so nothing calls `playForBots`.
- Today the bots have always played before a game can be paused, so `playForBots` finds nothing to do in `resume`. It is there for a position that becomes a bot during a pause, which will come with the players who go away.
- The match is only replaced after a rule has returned a new one. So when an error is raised, the old match is still there, complete.
- `playForBots` ends when a player of the client must act, or when the game is over. Without a limit of main turns, a bot gives a Final Answer sooner or later, so the match ends. With the seed `AlwaysHighest` it never does, so such a test needs a limit of main turns.
- If the random move of an action is not one that it accepts, the error is not caught in `playForBots`. It is a mistake in that action.
- The client chooses the unit of time, such as seconds. The current time and the time limits must use the same one. A saved game keeps that unit, because its remaining time and its time limits are in it.
