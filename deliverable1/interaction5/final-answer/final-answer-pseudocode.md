# Final Answer: pseudocode

## 1. Responsibility

Decide whether a player's single final answer exactly matches the correct collection of items. The answer is given once and is judged once.

## 2. Domain rules

- An `Item` is a plain number (for example `1`, `3`, `9`). Items are compared by equality. Item identity is out of scope for this interaction.
- The `CorrectCollection` has one or N items. It is never empty. It contains no duplicates.
- The `FinalAnswer` is the list of items the player submits, in one attempt.
- A `FinalAnswer` that is **empty**, contains a **duplicate**, or does **not have the same size** as the `CorrectCollection` is not an expected input. It raises the error `InvalidFinalAnswer`. It is not a result: it changes no state and does not eliminate anyone.
- A valid `FinalAnswer` (same size, no duplicates, not empty) is **correct** only if it contains every item of the `CorrectCollection`.
- The number of remaining players is always 1 or more. A match always ends with exactly one `Winner`: there is no outcome with nobody winning, and never more than one winner.
- The automatic win for the last remaining player applies only after an elimination, never after a correct answer.
- Order does not matter: `{9, 1, 3}` matches `{1, 3, 9}`.
- A valid answer with a wrong item (same size, one correct item missing) is **incorrect**.
- Only one attempt is allowed. The result is final.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Game results (T):** the function returns `Correct` or `Incorrect`.
- **Invalid input (I):** the function raises `InvalidFinalAnswer`. It is an expected error for an unexpected answer, not a result.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

### 3.1 Game results

| # | Given (correct collection) | When (final answer) | Then (result) |
|---|---|---|---|
| T1 | `[1, 3, 9]` | `[1, 3, 9]` | `Correct` |
| T2 | `[1, 3, 9]` | `[9, 1, 3]` | `Correct` (order ignored) |
| T3 | `[1, 3, 9]` | `[1, 3, 8]` | `Incorrect` (same size, one correct item missing) |
| T4 | `[1]` | `[1]` | `Correct` (single item, the starting case) |
| T5 | `[1]` | `[2]` | `Incorrect` (single wrong item) |

### 3.2 Invalid input

| # | Given (correct collection) | When (final answer) | Then (error) |
|---|---|---|---|
| I1 | `[1, 3, 9]` | `[1, 3]` | `InvalidFinalAnswer` (size differs from the correct collection) |
| I2 | `[1, 3, 9]` | `[1, 3, 9, 5]` | `InvalidFinalAnswer` (size differs from the correct collection) |
| I3 | `[1, 3, 9]` | `[]` | `InvalidFinalAnswer` (empty answer) |
| I4 | `[1, 3, 9]` | `[1, 1, 3]` | `InvalidFinalAnswer` (duplicate item) |
| I5 | `[1, 3, 9]` | `[1, 1, 3, 9]` | `InvalidFinalAnswer` (duplicate item) |
| I6 | `[1]` | `[]` | `InvalidFinalAnswer` (empty answer) |

### 3.3 Precondition failures

| # | Given (correct collection) | When (final answer) | Then (assert fails) |
|---|---|---|---|
| P1 | `[]` | any answer | `size(correctCollection) >= 1` |
| P2 | `[1, 1, 3]` | any answer | `no duplicates in correctCollection` |

## 4. Pseudocode

```
error InvalidFinalAnswer(reason)

function evaluateFinalAnswer(correctCollection, finalAnswer):
    assert size(correctCollection) >= 1        # precondition: never empty
    assert no duplicates in correctCollection  # precondition: it is a set

    if size(finalAnswer) is equal to 0:
        raise InvalidFinalAnswer("empty answer")

    if finalAnswer contains a duplicate:
        raise InvalidFinalAnswer("duplicate item")

    if size(finalAnswer) is not equal to size(correctCollection):
        raise InvalidFinalAnswer("size differs from the correct collection")

    for each item in correctCollection:
        if item is not in finalAnswer:
            return Incorrect

    return Correct
```

Notes:

- The empty, duplicate, and size checks run first, because they are unexpected inputs and not game results.
- The size check is strict. It stops a player from gaining an advantage by submitting extra items or fewer items.
- With a valid answer of equal size and every correct item present, the answer cannot contain an extra item. The checks together cover T3 and I1 to I5.
- The function returns a result (`Correct` or `Incorrect`) or raises `InvalidFinalAnswer`. It never changes game state. Scoring and turn flow belong to other modules.

## 5. Win and lose rule (added in interaction 3)

The outcome of a final answer is a pure rule. It knows nothing about players or turns, so `turn-flow` can apply it.

### Test cases (given / when / then)

Same three kinds as section 3.

**Game results**

| # | Given | When | Then (result) |
|---|---|---|---|
| W1 | `[1, 3, 9]` | `resolveFinalAnswer([1, 3, 9], [1, 3, 9])` | `Won` |
| W2 | `[1, 3, 9]` | `resolveFinalAnswer([1, 3, 9], [1, 3, 8])` | `Lost` |
| W3 | 1 player remaining | `resolveLastRemaining(1)` | `Won` (no answer needed) |
| W4 | 2 players remaining | `resolveLastRemaining(2)` | `Undecided` |

**Invalid input**

| # | Given | When | Then (error) |
|---|---|---|---|
| I7 | `[1, 3, 9]` | `resolveFinalAnswer([1, 3, 9], [])` | `InvalidFinalAnswer` propagates; no `Won` or `Lost` |

**Precondition failures**

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P3 | 0 players remaining | `resolveLastRemaining(0)` | `remainingCount >= 1` |

### Pseudocode

```
function resolveFinalAnswer(correctCollection, finalAnswer):
    if evaluateFinalAnswer(correctCollection, finalAnswer) is Correct:
        return Won
    return Lost                       # InvalidFinalAnswer is not caught here; it propagates

function resolveLastRemaining(remainingCount):
    assert remainingCount >= 1                # precondition: zero remaining players never occurs
    if remainingCount is equal to 1:
        return Won
    return Undecided
```

Notes:

- `resolveFinalAnswer` gives the outcome of one valid answer. `resolveLastRemaining` gives the automatic win. Neither changes any player's status; `turn-flow` does that.
- `resolveLastRemaining` runs right after each elimination. When the count reaches 1, that player wins before any further turn, so the count never reaches 0.
- `resolveLastRemaining` applies only after a `Lost` answer, never after a `Won` answer. A `Won` answer ends the match, so a match never has more than one `Winner`.
