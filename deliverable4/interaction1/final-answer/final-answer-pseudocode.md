# Final Answer: pseudocode

## 1. Responsibility

Decide whether a player's single final answer exactly matches the Final Answer Set. The answer is given once and is judged once.

## 2. Domain rules

- An `Item` is a plain number (for example `1`, `3`, `9`). Items are compared by equality. Item identity is out of scope for now.
- The `FinalAnswerSet` is the partition's subset of items to be guessed (the Final Answer Set, see `item-collection`). That module guarantees it is not empty, has no duplicates and is smaller than the Global Item Set.
- The `FinalAnswer` is the list of items the player submits, in one attempt.
- A `FinalAnswer` that is **empty**, contains a **duplicate**, contains an item **not in the Global Item Set**, or does **not have the same size** as the `FinalAnswerSet` is not an expected input. It raises the error `InvalidFinalAnswer`. It is not a result: it changes no state and does not eliminate anyone.
- A valid `FinalAnswer` (not empty, no duplicates, only global items, same size) is **correct** only if it contains every item of the `FinalAnswerSet`.
- The number of remaining players is always 1 or more. A match always ends with exactly one `Winner`: there is no outcome with nobody winning, and never more than one winner.
- The automatic win for the last remaining player applies only after an elimination, never after a correct answer.
- Order does not matter: `{9, 1, 3}` matches `{1, 3, 9}`.
- A valid answer with an incorrect item (same size, one correct item missing) is **incorrect**.
- Only one attempt is allowed. The outcome is final.
- Everyone sees the items of a Final Answer and whether it is correct, but the engine never says which items are incorrect. The Final Answer Set stays secret until there is a winner (see `turn-flow`).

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
error InvalidFinalAnswer(reason)

function evaluateFinalAnswer(partition, finalAnswer):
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

    for each item in finalAnswerSet.items:
        if item is not in finalAnswer:
            return Incorrect

    return Correct
```

Notes:

- The empty, duplicate, unknown item and size checks run first, because they are unexpected inputs and not game results.
- The size check is strict. It stops a player from gaining an advantage by submitting extra items or fewer items.
- With a valid answer of equal size and every correct item present, the answer cannot contain an extra item. The checks together cover T3, I1 to I5, I8 and I9.
- The function returns a result (`Correct` or `Incorrect`) or raises `InvalidFinalAnswer`. It never changes the match. Scoring and turn flow belong to other modules.

## 5. Win and lose rule

The outcome of a final answer is a pure rule. It knows nothing about players or turns, so `turn-flow` can apply it.

### Test cases (given / when / then)

Same three kinds and notation as section 3. `P` is a partition with Final Answer Set `[1, 3, 9]`.

**Game results**

| # | Given | When | Then (result) |
|---|---|---|---|
| W1 | `P` | `outcomeOfFinalAnswer(P, [1, 3, 9])` | `Won` |
| W2 | `P` | `outcomeOfFinalAnswer(P, [1, 3, 8])` | `Lost` |
| W3 | 1 player remaining | `outcomeForRemainingPlayers(1)` | `Won` (no answer needed) |
| W4 | 2 players remaining | `outcomeForRemainingPlayers(2)` | `Undecided` |

**Invalid input**

| # | Given | When | Then (error) |
|---|---|---|---|
| I7 | `P` | `outcomeOfFinalAnswer(P, [])` | `InvalidFinalAnswer` propagates; no `Won` or `Lost` |

**Precondition failures**

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P3 | 0 players remaining | `outcomeForRemainingPlayers(0)` | `remainingPlayerCount >= 1` |

### Pseudocode

```
function outcomeOfFinalAnswer(partition, finalAnswer):
    if evaluateFinalAnswer(partition, finalAnswer) is Correct:
        return Won
    return Lost                       # InvalidFinalAnswer is not caught here; it propagates

function outcomeForRemainingPlayers(remainingPlayerCount):
    assert remainingPlayerCount >= 1                # precondition: zero remaining players never occurs
    if remainingPlayerCount is equal to 1:
        return Won
    return Undecided
```

Notes:

- `outcomeOfFinalAnswer` gives the outcome of one valid answer. `outcomeForRemainingPlayers` gives the automatic win. Neither changes any player's status; `turn-flow` does that.
- `outcomeForRemainingPlayers` runs right after each elimination. When the count reaches 1, that player wins before any further turn, so the count never reaches 0.
- `outcomeForRemainingPlayers` applies only after a `Lost` answer, never after a `Won` answer. A `Won` answer ends the match, so a match never has more than one `Winner`.

## 6. As an action

Giving a Final Answer is an action (see `action`). This section fills in its blueprint. No rule above changes.

### Domain rules

- It is a main action: a player picks it on their turn. It requires nothing next.
- Its move is the `FinalAnswer`. The allowed moves are all the valid ones, correct or incorrect. An invalid one is not allowed and raises `InvalidFinalAnswer`.
- It is always an `ActiveAction`. The Global Item Set has at least 3 items, and the Final Answer Set is never empty and never all of them, so there are always at least 3 allowed moves.

### Test cases (given / when / then)

**Results**

| # | Given | When | Then |
|---|---|---|---|
| A1 | position 1 is still in the match | `startMainAction(FinalAnswerAction, 1, false)` | `FinalAnswerAction` by position 1 |
| A2 | the action of A1, positions `[1, 2, 3]` | `requiredActions(action, positions)` | empty: nobody must act next |
| A3 | Global Item Set `[1, 2, 3]`, Final Answer Set `[1]` (the smallest game) | `evaluateFinalAnswer` with `[1]`, `[2]` and `[3]` | `Correct`, `Incorrect` and `Incorrect`: none is an error, so all three moves are allowed |
| A4 | the three allowed moves of A3 | `activeOrPassive([[1], [2], [3]])` | `ActiveAction`, even in the smallest game |

**Precondition failures**

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P4 | position 1 is eliminated | `startMainAction(FinalAnswerAction, 1, true)` | `actorIsEliminated is false` (from `action`) |

### Pseudocode

```
FinalAnswerAction = ActionKind { origin: Main, requires: none }
```

Notes:

- `startMainAction`, `requiredActions` and `activeOrPassive` come from `action`.
- Three names are close: `FinalAnswerAction` is the action, `FinalAnswer` is its move, and `FinalAnswerSet` is what the move is judged against.
