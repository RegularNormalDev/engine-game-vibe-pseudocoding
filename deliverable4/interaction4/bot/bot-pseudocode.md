# Bot: pseudocode

## 1. Responsibility

Pick a move for a bot, which is a player that the Engine plays.

### What is still to review

| Rule | Where | Still to review |
|---|---|---|
| How a bot plays | `botMove` | Always at random, and it remembers nothing, so it is a weak player. A custom bot would play in its own way |
| What a bot knows | `botMove` | It receives every set, only to pass them to the functions of the action. A custom bot that decides something must only get what a player may know (see `matchSeenBy` of `match`) |
| Who must act | `botMove` | It picks a move for the only player who must act. In "we go", several players act at the same time |

## 2. Domain rules

- The client chooses how many bots a game has, from none (see `game-settings`). `game-session` asks for their moves, and submits them like the moves of any player.
- A bot plays at random, and never waits.
- On its main turn, a bot picks one of the available main actions. It picks an ending action, which is one that can end the match, 1 time in 5 on average. So a whole match lasts longer than if every action had the same chance, but it always ends sooner or later.
- If all the available actions are ending actions, or none of them is, all of them have the same chance.
- The action itself gives the random move. In a sub turn, the bot submits one of its allowed moves.
- This module names no action, so a new one needs no change here. Today, the only ending action is the Final Answer.
- Every random choice is made in `randomness`. This module only says what to choose from.
- A bot is not the same as the Engine responding for an eliminated player, or for one whose time ran out (see `sub-turn` and `turn`). Those players do not become bots.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into two kinds, tested differently:

- **Results (T, B):** the function returns an action, or a move that the rules accept.
- **Invalid input:** none. No client calls this module.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

`Ask`, `Tell` and `End` are made-up main actions, and only `End` can end a match. `Ask` requires the made-up chained action `Reply`, whose allowed moves are `x` and `y`. The random move of `Ask` is `m`.

### 3.1 Which main action

`When` is always `botMainAction(available, randomInteger)`.

| # | Given | Then |
|---|---|---|
| T1 | `[Ask, End]`; `randomInteger` returns the lowest value, then the highest | `End`, then `Ask` |
| T2 | `[Ask, End]`; `randomInteger` is not fixed, 5000 calls | `End` between 800 and 1200 times (1000 expected). All the others are `Ask` |
| T3 | `[Ask, Tell, End]`; `randomInteger` is not fixed, 5000 calls | `End` between 800 and 1200 times, and `Ask` and `Tell` at least 1700 times each (2000 expected) |
| T4 | only `End`; `randomInteger` is not fixed, 100 calls | Always `End`: there is nothing else to pick |
| T5 | `[Ask, Tell]`; `randomInteger` returns the lowest value, then the highest | `Ask`, then `Tell`: none of them can end the match |

### 3.2 Which move

`When` is always `botMove(match, partition, randomInteger)`. The real match has 3 players, `[GuessAction, FinalAnswerAction]`, and the partition `P` of `match`: Global Item Set `[1, 2, ..., 10]`, Final Answer Set `[1, 2]`, and Player Sets `[3, 4]`, `[5, 6]` and `[7, 8]`.

| # | Given | Then |
|---|---|---|
| B1 | a new match with only `Ask` | `Ask` with `m` |
| B2 | position 1 did `Ask`, so 2 must reply; `randomInteger` returns the lowest value, then the highest | `x`, then `y` |
| B3 | a new real match; `randomInteger` returns the lowest value, then the highest | The Final Answer `[1, 2]`, and then the guess `[10, 1]` |
| B4 | a new real match; `randomInteger` is not fixed, 300 calls | `submitMove` accepts every move for position 1 |
| B5 | position 1 guessed `[5, 7]`, so 2 must respond; `randomInteger` is not fixed | `Show 5`, the only allowed move |
| B6 | any of these cases | The match and the partition stay as they were |

### 3.3 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | no main actions | `botMainAction([], randomInteger)` | `available is not empty` |

## 4. Pseudocode

```
BotTurnsPerEndingAction = 5      # on average, a bot picks an ending action on 1 of these main turns

function botMove(match, partition, randomInteger):         # for the bot that must act now
    if match.subTurn is not none:
        return randomChainedMove(match.subTurn, partition, randomInteger)
    kind = botMainAction(availableMainActions(match), randomInteger)
    return ChosenAction { kind, move: kind.randomMainMove(partition, randomInteger) }

function botMainAction(available, randomInteger):
    assert available is not empty
    ending = every kind in available that has canEndMatch
    others = every kind in available that does not have it

    if others is empty:
        return pickOneOf(ending, randomInteger)
    if ending is empty:
        return pickOneOf(others, randomInteger)
    if isOneTimeIn(BotTurnsPerEndingAction, randomInteger):
        return pickOneOf(ending, randomInteger)
    return pickOneOf(others, randomInteger)
```

Notes:

- `availableMainActions` comes from `match`, `randomChainedMove` comes from `sub-turn`, `ChosenAction` comes from `main-turn`, and `pickOneOf` and `isOneTimeIn` come from `randomness`. `canEndMatch` and `randomMainMove` belong to the kind of each main action (see `action`).
- A random guess or Final Answer uses items of the whole Global Item Set, so a bot does not cheat (see `guess` and `final-answer`).
- If the random move of an action is not one that it accepts, that is a mistake in the action, not in the bot.
