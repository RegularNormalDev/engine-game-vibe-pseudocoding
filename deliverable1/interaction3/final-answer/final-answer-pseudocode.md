# Final Answer: pseudocode

## 1. Responsibility

Decide whether a player's single final answer exactly matches the correct collection of items. The answer is given once and is judged once.

## 2. Domain rules

- An `Item` is a plain number (for example `1`, `3`, `9`). Items are compared by equality. Item identity is out of scope for this interaction.
- The `CorrectCollection` has one or N items. It is never empty. It contains no duplicates.
- The `FinalAnswer` is the list of items the player submits, in one attempt.
- The answer is **correct** only if all of these hold:
  1. It has exactly the same number of items as the `CorrectCollection`.
  2. It contains no duplicates.
  3. It contains every item of the `CorrectCollection`.
- Order does not matter: `{9, 1, 3}` matches `{1, 3, 9}`.
- Fewer items, more items, a duplicate, a wrong item, or an empty answer each make the answer **incorrect**.
- Only one attempt is allowed. The result is final.

## 3. Test cases

Written before the behavior. Each case is given / when / then.

| # | Given (correct collection) | When (final answer) | Then (result) |
|---|---|---|---|
| T1 | `[1, 3, 9]` | `[1, 3, 9]` | Correct |
| T2 | `[1, 3, 9]` | `[9, 1, 3]` | Correct (order ignored) |
| T3 | `[1, 3, 9]` | `[1, 3]` | Incorrect (fewer items than the correct collection) |
| T4 | `[1, 3, 9]` | `[1, 3, 9, 5]` | Incorrect (more items than the correct collection) |
| T5 | `[1, 3, 9]` | `[1, 3, 8]` | Incorrect (same size, one correct item missing) |
| T6 | `[1, 3, 9]` | `[]` | Incorrect (empty answer) |
| T7 | `[1, 3, 9]` | `[1, 1, 3]` | Incorrect (duplicate, and fewer distinct items) |
| T8 | `[1, 3, 9]` | `[1, 1, 3, 9]` | Incorrect (duplicate, and more items than the correct collection) |
| T9 | `[1]` | `[1]` | Correct (single item, the starting case) |
| T10 | `[1]` | `[2]` | Incorrect (single wrong item) |
| T11 | `[1]` | `[]` | Incorrect (empty answer against one item) |
| T12 | `[]` | any answer | Invalid setup: the correct collection must not be empty (see precondition in section 4) |

## 4. Pseudocode

```
function evaluateFinalAnswer(correctCollection, finalAnswer):
    assert size(correctCollection) >= 1        # precondition: never empty
    assert no duplicates in correctCollection  # precondition: it is a set

    if size(finalAnswer) is not equal to size(correctCollection):
        return Incorrect

    if finalAnswer contains a duplicate:
        return Incorrect

    for each item in correctCollection:
        if item is not in finalAnswer:
            return Incorrect

    return Correct
```

Notes:

- The size check is strict. It is what stops a player from gaining an advantage by submitting extra items.
- The duplicate check is stated explicitly to match decision D2. Membership alone would also reject a duplicate, because a duplicate always leaves one correct item missing when the size is equal. The explicit check makes the rule readable and keeps it from depending on that subtle fact.
- With equal size, no duplicates, and every correct item present, the final answer cannot contain an extra item. The three checks together cover T3 to T8.
- The function returns a result (`Correct` or `Incorrect`). It does not change game state. Scoring and turn flow belong to other modules.

## 5. Win and lose rule (added in interaction 3)

The outcome of a final answer is a pure rule. It knows nothing about players or turns, so `turn-flow` can apply it.

### Test cases (given / when / then)

| # | Given | When | Then |
|---|---|---|---|
| W1 | `[1, 3, 9]` | `resolveFinalAnswer([1, 3, 9], [1, 3, 9])` | `Won` |
| W2 | `[1, 3, 9]` | `resolveFinalAnswer([1, 3, 9], [1, 3])` | `Lost` |
| W3 | 1 player remaining | `resolveLastRemaining(1)` | `Won` (no answer needed) |
| W4 | 2 players remaining | `resolveLastRemaining(2)` | `Undecided` |
| W5 | 0 players remaining | `resolveLastRemaining(0)` | `Undecided` (nobody wins) |

### Pseudocode

```
function resolveFinalAnswer(correctCollection, finalAnswer):
    if evaluateFinalAnswer(correctCollection, finalAnswer) is Correct:
        return Won
    return Lost

function resolveLastRemaining(remainingCount):
    if remainingCount is equal to 1:
        return Won
    return Undecided
```

Notes:

- `resolveFinalAnswer` gives the outcome of one answer. `resolveLastRemaining` gives the automatic win. Neither changes any player's status; `turn-flow` does that.
