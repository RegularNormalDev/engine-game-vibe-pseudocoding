# Final Answer: pseudocode

## 1. Responsibility

Decide whether a player's single final answer exactly matches the Final Answer Set. The answer is given once and is judged once: it wins the match, or eliminates the player.

## 2. Domain rules

- An `Item` is a plain number (for example `1`, `3`, `9`). Items are compared by equality. Item identity is out of scope for now.
- The `FinalAnswerSet` is the partition's subset of items to be guessed (the Final Answer Set, see `item-collection`). That module guarantees it is not empty, has no duplicates and is smaller than the Global Item Set.
- The `FinalAnswer` is the list of items the player submits, in one attempt.
- A `FinalAnswer` that is **empty**, contains a **duplicate**, contains an item **not in the Global Item Set**, or does **not have the same size** as the `FinalAnswerSet` is not an expected input. It raises the error `InvalidFinalAnswer`. It is not a result: it changes no state and does not eliminate anyone.
- A valid `FinalAnswer` (not empty, no duplicates, only global items, same size) is **correct** only if it contains every item of the `FinalAnswerSet`.
- Order does not matter: `{9, 1, 3}` matches `{1, 3, 9}`.
- A valid answer with an incorrect item (same size, one correct item missing) is **incorrect**.
- Only one attempt is allowed. The outcome is final.
- Everyone sees the items of a Final Answer and whether it is correct, but the engine never says which items are incorrect. The Final Answer Set stays secret until there is a winner (see `match`).

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Game results (T):** the function returns `Correct` or `Incorrect`.
- **Invalid input (I):** the function raises `InvalidFinalAnswer`. It is an expected error for an unexpected answer, not a result.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

In all cases the Global Item Set is `[1, 2, ..., 9]`. "Final Answer Set `[...]`" means a partition of that set whose Final Answer Set holds those items.

### 3.1 Game results

| # | Given (Final Answer Set) | When (final answer) | Then (result) |
|---|---|---|---|
| T1 | `[1, 3, 9]` | `[1, 3, 9]` | `Correct` |
| T2 | `[1, 3, 9]` | `[9, 1, 3]` | `Correct` (order ignored) |
| T3 | `[1, 3, 9]` | `[1, 3, 8]` | `Incorrect` (same size, one correct item missing) |
| T4 | `[1]` | `[1]` | `Correct` (single item, the starting case) |
| T5 | `[1]` | `[2]` | `Incorrect` (single incorrect item) |

### 3.2 Invalid input

| # | Given (Final Answer Set) | When (final answer) | Then (error) |
|---|---|---|---|
| I1 | `[1, 3, 9]` | `[1, 3]` | `InvalidFinalAnswer` (size differs from the Final Answer Set) |
| I2 | `[1, 3, 9]` | `[1, 3, 9, 5]` | `InvalidFinalAnswer` (size differs from the Final Answer Set) |
| I3 | `[1, 3, 9]` | `[]` | `InvalidFinalAnswer` (empty answer) |
| I4 | `[1, 3, 9]` | `[1, 1, 3]` | `InvalidFinalAnswer` (duplicate item) |
| I5 | `[1, 3, 9]` | `[1, 1, 3, 9]` | `InvalidFinalAnswer` (duplicate item) |
| I6 | `[1]` | `[]` | `InvalidFinalAnswer` (empty answer) |
| I8 | `[1, 3, 9]` | `[1, 3, 99]` | `InvalidFinalAnswer` (item is not in the global item set) |
| I9 | `[1, 3, 9]` | `[99]` | `InvalidFinalAnswer` (item is not in the global item set; checked before size) |

### 3.3 Precondition failures

| # | Given (Final Answer Set) | When (final answer) | Then (assert fails) |
|---|---|---|---|
| P1 | a partition with no Final Answer Set | any answer | `finalAnswerSet is not none` |

## 4. Pseudocode

```
error InvalidFinalAnswer(reason) is an InvalidMove

function acceptFinalAnswer(partition, finalAnswer):    # correct or incorrect, but valid
    finalAnswerSet = findSubset(partition, FinalAnswerSet)
    assert finalAnswerSet is not none       # precondition: there is something to guess

    if size(finalAnswer) is equal to 0:
        raise InvalidFinalAnswer("empty answer")

    if finalAnswer contains a duplicate:
        raise InvalidFinalAnswer("duplicate item")

    if any item in finalAnswer is not in partition.globalItemSet:
        raise InvalidFinalAnswer("item is not in the global item set")

    if size(finalAnswer) is not equal to size(finalAnswerSet.items):
        raise InvalidFinalAnswer("size differs from the Final Answer Set")

    return finalAnswer

function evaluateFinalAnswer(partition, finalAnswer):
    acceptFinalAnswer(partition, finalAnswer)          # InvalidFinalAnswer, if raised here, propagates

    finalAnswerSet = findSubset(partition, FinalAnswerSet)
    for each item in finalAnswerSet.items:
        if item is not in finalAnswer:
            return Incorrect

    return Correct
```

Notes:

- The empty, duplicate, unknown item and size checks run first, because they are unexpected inputs and not game results.
- The size check is strict. It stops a player from gaining an advantage by submitting extra items or fewer items.
- With a valid answer of equal size and every correct item present, the answer cannot contain an extra item. The checks together cover T3, I1 to I5, I8 and I9.
- `evaluateFinalAnswer` returns a result (`Correct` or `Incorrect`) or raises `InvalidFinalAnswer`. It never changes the match.

## 5. Win and lose rule

The outcome of a final answer is a pure rule. `main-turn` applies it to the match, without knowing which action it comes from.

### Test cases (given / when / then)

Same three kinds and notation as section 3. `P` is a partition with Final Answer Set `[1, 3, 9]`.

**Game results**

| # | Given | When | Then (result) |
|---|---|---|---|
| W1 | `P` | `outcomeOfFinalAnswer(P, [1, 3, 9])` | `Won` |
| W2 | `P` | `outcomeOfFinalAnswer(P, [1, 3, 8])` | `Lost` |

**Invalid input**

| # | Given | When | Then (error) |
|---|---|---|---|
| I7 | `P` | `outcomeOfFinalAnswer(P, [])` | `InvalidFinalAnswer` propagates; no `Won` or `Lost` |

### Pseudocode

```
function outcomeOfFinalAnswer(partition, finalAnswer):
    if evaluateFinalAnswer(partition, finalAnswer) is Correct:
        return Won
    return Lost                       # InvalidFinalAnswer is not caught here; it propagates
```

Notes:

- `outcomeOfFinalAnswer` gives the outcome of one valid answer, and changes nothing.
- When an incorrect answer leaves only one player, that player wins at once. That is a rule of `match`, not of this module.

## 6. As an action

Giving a Final Answer is an action (see `action`). This section fills in its blueprint. No rule above changes.

### Domain rules

- It is a main action: a player picks it on their turn. It requires nothing next.
- Its move is the `FinalAnswer`. The allowed moves are all the valid ones, correct or incorrect. An invalid one is not allowed and raises `InvalidFinalAnswer`.
- It is always an `ActiveAction`. The Global Item Set has at least 3 items, and the Final Answer Set is never empty and never all of them, so there are always at least 3 allowed moves.
- A correct answer makes the player the `Winner`, which ends the match at once.
- An incorrect answer makes the player `Eliminated`, so nobody gives a second Final Answer.
- Nothing in its outcome is hidden: everyone sees whether it `Won` or `Lost`.
- It can end a match, because its player wins or is eliminated.
- When the Engine gives a Final Answer, it picks random items of the whole Global Item Set. It does not look at the Final Answer Set, except for its size.

### Test cases (given / when / then)

**Results**

| # | Given | When | Then |
|---|---|---|---|
| A1 | position 1 is still in the match | `startMainAction(FinalAnswerAction, 1, false)` | `FinalAnswerAction` by position 1 |
| A2 | the action of A1, positions `[1, 2, 3]` | `requiredActions(action, positions)` | empty: nobody must act next |
| A3 | Global Item Set `[1, 2, 3]`, Final Answer Set `[1]` (the smallest game) | `evaluateFinalAnswer` with `[1]`, `[2]` and `[3]` | `Correct`, `Incorrect` and `Incorrect`: none is an error, so all three moves are allowed |
| A4 | the three allowed moves of A3 | `activeOrPassive([[1], [2], [3]])` | `ActiveAction`, even in the smallest game |
| A5 | `P` | `acceptFinalAnswer` with `[1, 3, 9]` and with `[1, 3, 8]` | Both accepted: allowed does not mean correct |
| A6 | `P` | `FinalAnswerAction.outcomeOf(P, action, finalAnswer, [], [])` for `[1, 3, 9]` and `[1, 3, 8]` | `Won` and `Lost`, as in W1 and W2 |
| A7 | the outcomes `Won` and `Lost` | `FinalAnswerAction.statusAfter(outcome)` for each | `Winner` and `Eliminated` |
| A8 | the outcomes `Won` and `Lost` | `FinalAnswerAction.outcomeSeenBy(outcome, position)` for every player | The same outcome: nothing is `Hidden` |
| A9 | `P`; `randomInteger` returns the lowest value, then the highest | `FinalAnswerAction.randomMainMove(P, randomInteger)` for each | `[1, 2, 3]`, then `[9, 1, 2]`. `acceptFinalAnswer` accepts both |
| A10 | `FinalAnswerAction` | `validateMainAction(FinalAnswerAction)`, and its `canEndMatch` | `Valid`, and `true` |

**Invalid input**

| # | Given | When | Then (error) |
|---|---|---|---|
| I10 | `P` | `acceptFinalAnswer` with the answers of I1, I3, I4 and I8 | The same errors as `evaluateFinalAnswer` |

**In a match**

These cases are played through `playMainAction` of `main-turn`. The partition has Global Item Set `[1, 2, ..., 10]`, Final Answer Set `[1, 2]`, Player Sets `[3, 4]` (position 1), `[5, 6]` (position 2) and `[7, 8]` (position 3), and Remaining Item Set `[9, 10]`. There are 3 players and it is position 1's turn, unless stated otherwise.

| # | Given | When | Then |
|---|---|---|---|
| F2 | a new match | position 1 gives the Final Answer `[1, 2]` | Position 1 is the only `Winner`, and the match is over |
| F3 | a new match | position 1 gives the incorrect Final Answer `[1, 3]` | Position 1 is `Eliminated`, and the match is not over. The turn is kept with the outcome `Lost` |
| F5 | position 1 is `Eliminated`, and it is position 2's turn; the answer comes from `pickRandomItems` with a random source that returns the highest value | position 2 gives that incorrect Final Answer | Position 3, the last `Active` player, is the `Winner` at once, without giving a Final Answer. Exactly one `Winner` |
| F6 | 2 players | position 1 gives an incorrect Final Answer | Position 1 is `Eliminated`, and position 2 is the `Winner` at once |
| F7 | 2 players | position 1 gives the Final Answer `[2, 1]` | Position 1 is the `Winner`, and position 2 stays `Active`: exactly one `Winner` |
| F8 | position 1 is `Eliminated`, and it is position 2's turn | position 2 gives the Final Answer `[1, 2]` | Only position 2 is the `Winner`. Position 3 stays `Active` |
| F9 | the smallest game: Global Item Set `[1, 2, 3]`, Final Answer Set `[1]`, Player Sets `[2]` and `[3]` | position 1 gives the incorrect Final Answer `[3]` | Position 2 is the `Winner` at once |
| F10 | a new match | position 1 gives an empty Final Answer, one with a duplicate, one with an item not in the Global Item Set, or one with a different size | `InvalidFinalAnswer`; no status changes, and no turn is kept |

**Precondition failures**

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P4 | position 1 is eliminated | `startMainAction(FinalAnswerAction, 1, true)` | `actorIsEliminated is false` (from `action`) |

### Pseudocode

```
FinalAnswerAction = ActionKind {
    origin: Main,
    requires: none,
    canEndMatch: true,
    acceptMainMove: acceptFinalAnswer,
    outcomeOf: outcomeOfFinalAnswerAction,
    statusAfter: statusAfterFinalAnswer,
    outcomeSeenBy: finalAnswerOutcomeSeenBy,
    randomMainMove: randomFinalAnswer
}

function outcomeOfFinalAnswerAction(partition, action, finalAnswer, required, moves):    # nobody else acts, so both lists are empty
    return outcomeOfFinalAnswer(partition, finalAnswer)

function statusAfterFinalAnswer(outcome):
    if outcome is Won:
        return Winner
    return Eliminated

function finalAnswerOutcomeSeenBy(outcome, viewerPosition):
    return outcome                                     # everyone sees it

function randomFinalAnswer(partition, randomInteger):  # any items of the Global Item Set, correct or not
    finalAnswerSet = findSubset(partition, FinalAnswerSet)
    return pickRandomItems(partition.globalItemSet, size(finalAnswerSet.items), randomInteger)
```

Notes:

- The other modules use a Final Answer only through what `FinalAnswerAction` gives them.
- `startMainAction`, `requiredActions`, `activeOrPassive`, `validateMainAction` and `InvalidMove` come from `action`, and `pickRandomItems` comes from `randomness`.
- Three names are close: `FinalAnswerAction` is the action, `FinalAnswer` is its move, and `FinalAnswerSet` is what the move is judged against.
