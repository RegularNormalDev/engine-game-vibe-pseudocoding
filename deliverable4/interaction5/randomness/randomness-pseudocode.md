# Randomness: pseudocode

## 1. Responsibility

Make every random choice of the game: pick distinct items from a set, put a list in random order, pick one of a list, and say when something that happens 1 time in a few must happen.

### What is still to review

| Rule | Where | Still to review |
|---|---|---|
| How hard it is to work out a random choice | `nextRandomInteger` | The generator is fair, but not secure. There are about 2 billion seeds, so a program could try them all against what a player sees, and find the hidden sets. A secure one is needed before real players compete online. Only this module would change |

## 2. Domain rules

### What it chooses

- The `GlobalItemSet` is defined by `item-collection`: the unique set of all items in the game, with at least 3 items and no duplicates. Items are plain numbers.
- The set to pick from, `itemSet`, is the `GlobalItemSet`, or what is left of it while the Player Sets are distributed (see `item-distribution`). That can be as few as 2 items, so this module has its own minimum: one item to pick and one to leave.
- A `Selection` is a list of distinct items from the `itemSet` with a requested size `count`. It becomes an `ItemSubset` only when `item-collection` creates one from it.
- `count` must satisfy `1 <= count < size(itemSet)`. A selection is never the whole set.
- Every item in a `Selection` comes from the `itemSet`, appears once, and is chosen with equal probability.
- The order of a `Selection` is random. Callers must not depend on it.
- Putting a list in random order is not a selection: it keeps every entry of the list, and every order has the same probability. It is used for the positions of the players (see `match`).
- Picking one of a list is not a selection either: the list can hold anything, such as moves or main actions, and it can have only one entry. Every entry has the same probability.
- Some things do not happen always, but 1 time in a few, on average. This module says each time whether it happens now (see `bot`).
- Every random choice of the Engine is made here. The other modules say what to choose from, and only pass on the random state.
- The module does not change the `itemSet` or the list.

### The random state

- Every random choice comes from a random state, which is only a number. The function returns a `RandomChoice`: what was chosen, and the next random state.
- So these functions are pure, like all the others: the same random state and the same list always give the same choice. They hold nothing, and change nothing.
- Whoever makes the next choice must use the next random state. The old one would give the same number again.
- The seed is the first random state of a game. The client gives it (see `game-session`), and all the random choices of the game follow from it.
- A seed is a whole number from 1 to 2147483646. The client must pick it at random. With one that is easy to guess, such as 1 or the date, a player could repeat the game and see everything.
- There are two fixed random states, only for tests. `AlwaysLowest` always gives the lowest number, and `AlwaysHighest` the highest. The next random state is always the same one. They can be used as a seed too.

### The generator

- `nextRandomInteger` is the only function that makes a random number. It uses a known generator, called "minimal standard": multiply by 48271, and keep the remainder of dividing by 2147483647.
- The generator is a rule of the Engine, and not a choice of each language. So the same seed gives the same game in every implementation, and an old seed gives another game if the generator changes.
- The largest number in it is smaller than 2^53, so it is exact in every language, also in one where all numbers have decimals.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (T):** the function returns a selection, a list in random order, one entry of a list, yes or no, or a number. It can also say that a seed is `Valid`.
- **Invalid input (I):** the function returns `Invalid` with a reason, for a count outside `1 <= count < size`, or for something that is not a seed.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

How to read them:

- `When` leaves out the random state. If a case does not name one, every random state gives what `Then` says.
- `Then` says what was chosen. The next random state is only there when the case is about it.
- "Many calls" start with the seed 1, and each one uses the random state that the one before returned.

### 3.1 Results

| # | Given | When | Then |
|---|---|---|---|
| T1 | `GlobalItemSet = [1, 3, 9]` | `pickRandomItems(set, 1)` | Result has 1 item, and that item is in the set (smallest count) |
| T2 | `GlobalItemSet = [1, 3, 9]` | `pickRandomItems(set, 2)` | Result has 2 distinct items, all from the set (largest count, `size - 1`) |
| T3 | `GlobalItemSet = [1, 3, 9]`, `AlwaysLowest` | `pickRandomItems(set, 2)` | Result is deterministic: the first two items in the set's order |
| T4 | `GlobalItemSet = [1, 3, 9]`, many calls with `count = 1` | `pickRandomItems` repeated 3000 times | Each item is picked at least 800 times (roughly one third each) |
| T5 | `[1, 3]`, the 2 items left while the Player Sets are distributed | `pickRandomItems(set, 1)` | Result has 1 item, and that item is in the set (smallest set to pick from) |
| T6 | `[1, 2, 3]`, `AlwaysLowest`, and then `AlwaysHighest` | `randomOrderOf(list)` for each | `[1, 2, 3]`, and then `[3, 1, 2]` |
| T7 | `[1, 2, 3]`, many calls | `randomOrderOf(list)` repeated 6000 times | Each of the 6 orders comes up at least 800 times (1000 expected) |
| T8 | `[4]`, and an empty list | `randomOrderOf(list)` for each | The same list: there is only one order |
| T9 | `[1, 2, 3]`, `AlwaysHighest` | `randomOrderOf(list)` | The list passed in is still `[1, 2, 3]` |
| T10 | `[7]` | `pickOneOf(list)` | `7`: a list with one entry is fine here |
| T11 | `[a, b, c]`, `AlwaysLowest`, and then `AlwaysHighest` | `pickOneOf(list)` for each | `a`, and then `c` |
| T12 | `[a, b, c]`, many calls | `pickOneOf(list)` repeated 3000 times | Each entry is picked at least 800 times (1000 expected) |
| T13 | `AlwaysLowest`, and then `AlwaysHighest` | `isOneTimeIn(5)` for each | true, and then false |
| T14 | many calls | `isOneTimeIn(5)` repeated 5000 times | true between 800 and 1200 times (1000 expected) |
| T15 | many calls | `isOneTimeIn(1)` repeated 100 times | Always true |

**The random state**

| # | Given | When | Then |
|---|---|---|---|
| T16 | the seed 1 | `nextRandomInteger(1, 10)` | `2`, and the next random state is 48271 |
| T17 | many calls | `nextRandomInteger(1, 10)` repeated 10000 times | The last random state is 399268537. This is the published check of the generator, so every language must get it |
| T18 | the seed 5 | `nextRandomInteger(1, 10)` twice, both times with the seed 5 | The same number and the same next random state: nothing is remembered between two calls |
| T19 | the seed 5 | `nextRandomInteger(7, 7)` | `7`, and there is a next random state, as for any other choice |
| T20 | `AlwaysLowest`, and then `AlwaysHighest` | `nextRandomInteger(1, 10)` for each | `1`, and then `10`. The next random state is the same one |
| T21 | the seed 5; `[1, 2, 3]`, `[a, b, c]` and 5 | `pickRandomItems` with `count = 2`, `randomOrderOf`, `pickOneOf` and `isOneTimeIn` | The next random state is the one after 2, 3, 1 and 1 numbers: one for each entry that is drawn, and one for a yes or no |
| T22 | 1, 2147483646, `AlwaysLowest` and `AlwaysHighest` | `validateSeed(seed)` for each | `Valid`, all four |

### 3.2 Invalid input

| # | Given | When | Then |
|---|---|---|---|
| I1 | `GlobalItemSet = [1, 3, 9]` | `pickRandomItems(set, 3)` | `Invalid`: count must be smaller than the size of the set |
| I2 | `GlobalItemSet = [1, 3, 9]` | `pickRandomItems(set, 0)` | `Invalid`: count must be at least 1 |
| I3 | `GlobalItemSet = [1, 3, 9]` | `pickRandomItems(set, 4)` | `Invalid`: count must be smaller than the size of the set |
| I4 | 0, -1, 2147483647, 1.5 and `none` | `validateSeed(seed)` for each | `Invalid`: the seed must be a whole number from 1 to 2147483646, every time |

### 3.3 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | `[1]` | `pickRandomItems(set, 1)` | `size(itemSet) >= 2` |
| P2 | an empty set | `pickRandomItems(set, 1)` | `size(itemSet) >= 2` |
| P3 | `[1, 1, 3]` | `pickRandomItems(set, 1)` | `no duplicates in itemSet` |
| P4 | an empty list | `pickOneOf(list)` | `list is not empty` |
| P5 | a count of 0 | `isOneTimeIn(0)` | `count >= 1` |
| P6 | a lowest number that is higher than the highest one | `nextRandomInteger(2, 1)` | `low <= high` |

## 4. Pseudocode

### The random state

```
RandomMultiplier = 48271
RandomModulus    = 2147483647

record RandomChoice = { chosen, randomState }
    # chosen: what was chosen, such as a number, an item, a list or a move
    # randomState: the next one, for whoever makes the next choice
    #
    # a random state is a whole number from 1 to RandomModulus - 1, or AlwaysLowest, or AlwaysHighest

function validateSeed(seed):                         # a seed is the first random state of a game
    if seed is AlwaysLowest or seed is AlwaysHighest:
        return Valid
    if seed is not a whole number, or seed < 1, or seed >= RandomModulus:
        return Invalid "the seed must be a whole number from 1 to 2147483646"
    return Valid

function nextRandomInteger(low, high, randomState):  # a whole number from low to high, both included
    assert low <= high
    if randomState is AlwaysLowest:
        return RandomChoice { chosen: low, randomState }
    if randomState is AlwaysHighest:
        return RandomChoice { chosen: high, randomState }

    next = remainder of (randomState * RandomMultiplier) divided by RandomModulus
    distance = remainder of next divided by (high - low + 1)
    return RandomChoice { chosen: low + distance, randomState: next }
```

### The choices

Each one returns a `RandomChoice`.

```
function pickRandomItems(itemSet, count, randomState):    # itemSet: the Global Item Set, or what is left of it while distributing
    assert size(itemSet) >= 2                        # precondition: one item to pick and one to leave
    assert no duplicates in itemSet                  # precondition: it is a set

    if count < 1:
        return Invalid "count must be at least 1"
    if count >= size(itemSet):
        return Invalid "count must be smaller than the size of the set"

    return drawOneByOne(itemSet, count, randomState)

function randomOrderOf(list, randomState):           # the whole list, in random order
    return drawOneByOne(list, size(list), randomState)

function drawOneByOne(list, count, randomState):     # count different entries of the list, in the order in which they are drawn
    pool = copy of list
    drawn = empty list
    current = randomState

    for index from 0 to count - 1:
        place = nextRandomInteger(index, size(pool) - 1, current)    # pick from the entries not yet drawn
        swap pool[index] and pool[place.chosen]
        append pool[index] to drawn
        current = place.randomState

    return RandomChoice { chosen: drawn, randomState: current }

function pickOneOf(list, randomState):               # one entry of any list
    assert list is not empty                         # precondition: there is something to pick
    place = nextRandomInteger(0, size(list) - 1, randomState)
    return RandomChoice { chosen: list[place.chosen], randomState: place.randomState }

function isOneTimeIn(count, randomState):            # true 1 time in `count`, on average
    assert count >= 1
    number = nextRandomInteger(1, count, randomState)
    return RandomChoice { chosen: number.chosen is equal to 1, randomState: number.randomState }
```

Notes:

- `drawOneByOne` is a Fisher-Yates shuffle that stops after `count` entries. Each entry has the same chance of being drawn, and none can appear twice.
- The function copies the set, so the `itemSet` or the list is never changed.
- "Equal probability" is as close as whole numbers allow. The 2147483646 random states cannot always be split into equal parts, but for the lists of a game the difference is less than 1 in a million.
- The rule `count < size` is in `pickRandomItems`, so no caller can draw a whole set of items with it.
- The two fixed random states are plain data too, so a test uses the same functions as a real game.
