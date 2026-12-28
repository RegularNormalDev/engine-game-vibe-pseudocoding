# Randomness: pseudocode

## 1. Responsibility

Pick one or more distinct items at random from the Global Item Set, so that a match's Final Answer Set can be drawn from a smaller portion of it, and put a list in random order.

## 2. Domain rules

- The `GlobalItemSet` is defined by `item-collection`: the unique set of all items in the game, with at least 3 items and no duplicates. Items are plain numbers.
- The set to pick from, `itemSet`, is the `GlobalItemSet`, or what is left of it while the Player Sets are distributed (see `item-distribution`). That can be as few as 2 items, so this module has its own minimum: one item to pick and one to leave.
- A `Selection` is a list of distinct items from the `itemSet` with a requested size `count`. It becomes an `ItemSubset` only when `item-collection` creates one from it.
- `count` must satisfy `1 <= count < size(itemSet)`. A selection is never the whole set.
- Every item in a `Selection` comes from the `itemSet`, appears once, and is chosen with equal probability.
- The order of a `Selection` is random. Callers must not depend on it.
- Putting a list in random order is not a selection: it keeps every entry of the list, and every order has the same probability. It is used for the positions of the players (see `match`).
- The module does not change the `itemSet` or the list. Each call is independent.
- Randomness is injected as a dependency, `randomInteger(low, high)`, which returns an integer in `[low, high]` inclusive. This keeps the module testable and portable to any language.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (T):** the function returns a selection, or a list in random order.
- **Invalid input (I):** the function returns `Invalid` with a reason, for a count outside `1 <= count < size`.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

### 3.1 Results

| # | Given | When | Then |
|---|---|---|---|
| T1 | `GlobalItemSet = [1, 3, 9]` | `pickRandomItems(set, 1)` | Result has 1 item, and that item is in the set (smallest count) |
| T2 | `GlobalItemSet = [1, 3, 9]` | `pickRandomItems(set, 2)` | Result has 2 distinct items, all from the set (largest count, `size - 1`) |
| T3 | `GlobalItemSet = [1, 3, 9]`, random source always returns the lowest value | `pickRandomItems(set, 2)` | Result is deterministic: the first two items in the set's order |
| T4 | `GlobalItemSet = [1, 3, 9]`, many calls with `count = 1` | `pickRandomItems` repeated 3000 times | Each item is picked at least 800 times (roughly one third each) |
| T5 | `[1, 3]`, the 2 items left while the Player Sets are distributed | `pickRandomItems(set, 1)` | Result has 1 item, and that item is in the set (smallest set to pick from) |
| T6 | `[1, 2, 3]`, random source always returns the lowest value, and then always the highest | `randomOrderOf(list)` for each | `[1, 2, 3]`, and then `[3, 1, 2]` |
| T7 | `[1, 2, 3]`, many calls | `randomOrderOf(list)` repeated 6000 times | Each of the 6 orders comes up at least 800 times (1000 expected) |
| T8 | `[4]`, and an empty list | `randomOrderOf(list)` for each | The same list: there is only one order |
| T9 | `[1, 2, 3]`, random source always returns the highest value | `randomOrderOf(list)` | The list passed in is still `[1, 2, 3]` |

### 3.2 Invalid input

| # | Given | When | Then |
|---|---|---|---|
| I1 | `GlobalItemSet = [1, 3, 9]` | `pickRandomItems(set, 3)` | `Invalid`: count must be smaller than the size of the set |
| I2 | `GlobalItemSet = [1, 3, 9]` | `pickRandomItems(set, 0)` | `Invalid`: count must be at least 1 |
| I3 | `GlobalItemSet = [1, 3, 9]` | `pickRandomItems(set, 4)` | `Invalid`: count must be smaller than the size of the set |

### 3.3 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | `[1]` | `pickRandomItems(set, 1)` | `size(itemSet) >= 2` |
| P2 | an empty set | `pickRandomItems(set, 1)` | `size(itemSet) >= 2` |
| P3 | `[1, 1, 3]` | `pickRandomItems(set, 1)` | `no duplicates in itemSet` |

## 4. Pseudocode

```
function pickRandomItems(itemSet, count, randomInteger):    # itemSet: the Global Item Set, or what is left of it while distributing
    assert size(itemSet) >= 2                        # precondition: one item to pick and one to leave
    assert no duplicates in itemSet                  # precondition: it is a set

    if count < 1:
        return Invalid "count must be at least 1"
    if count >= size(itemSet):
        return Invalid "count must be smaller than the size of the set"

    return drawOneByOne(itemSet, count, randomInteger)

function randomOrderOf(list, randomInteger):         # the whole list, in random order
    return drawOneByOne(list, size(list), randomInteger)

function drawOneByOne(list, count, randomInteger):   # count different entries of the list, in the order in which they are drawn
    pool = copy of list
    drawn = empty list

    for index from 0 to count - 1:
        j = randomInteger(index, size(pool) - 1)     # pick from the entries not yet drawn
        swap pool[index] and pool[j]
        append pool[index] to drawn

    return drawn
```

Notes:

- `drawOneByOne` is a Fisher-Yates shuffle that stops after `count` entries. Each entry has the same chance of being drawn, and none can appear twice.
- The function copies the set, so the `itemSet` or the list is never changed.
- Passing `randomInteger` in makes the behavior deterministic in tests (T3) and keeps the rule independent of any language's random library.
- The rule `count < size` is in `pickRandomItems`, so no caller can draw a whole set of items with it.
