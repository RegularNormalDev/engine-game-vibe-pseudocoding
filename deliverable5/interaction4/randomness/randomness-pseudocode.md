# Randomness: pseudocode

## 1. Responsibility

Make every random choice of the game: pick distinct items from a set, put a list in random order, pick one of a list, and say when something that happens 1 time in a few must happen.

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

- Every random choice comes from a random state, which is only data: `{ seed, counter }`. The function returns a `RandomChoice`: what was chosen, and the next random state.
- So these functions are pure, like all the others: the same random state and the same list always give the same choice. They hold nothing, and change nothing.
- Whoever makes the next choice must use the next random state. The old one would give the same number again.
- The first random state of a game has its seed, and the counter at 0. After that, only the counter changes: it goes up by 1 for each hash that is used.
- The random state has the seed in it, so it is as secret as the seed. With it, anybody could repeat every random choice of the game, the ones already made too.
- A saved game has the random state too (see `snapshot`). So when it comes back, this module checks it: it must have only a seed and a counter, and the counter must be a whole number from 0 to 9007199254740991. That is 2^53 - 1, the largest whole number that is exact in every language.
- There are two fixed random states, only for tests. `AlwaysLowest` always gives the lowest number, and `AlwaysHighest` the highest. The next random state is always the same one. They can be used as a seed too.

### The seed

- The client gives it (see `game-session`), and all the random choices of the game follow from it.
- A seed has 256 bits. It is written as a text of exactly 64 characters, each one from `0` to `9` or from `a` to `f`. Each pair of characters is one byte in hexadecimal, so there are 32 bytes.
- There is only one way to write each seed. Capital letters, spaces, a `0x` at the start, another length, and anything that is not a text are refused. So is a whole number, which was a seed until delivery 4.
- The client must take the seed from the secure random source of its platform. With one that is easy to guess, such as a date or a small number, a player could repeat the game and see everything. The Engine cannot tell how a seed was picked, so it accepts any text with the right form.

### The generator

- `nextRandomInteger` is the only function that makes a random number. It is a secure generator: it gives the seed and the counter to SHA-256, a published standard (FIPS 180-4), and makes the number from the hash that comes back.
- Nobody can go back from the numbers to the seed. The only known way is to try every seed, and there are too many: 2^256.
- What goes into SHA-256 is always 40 bytes: the 32 of the seed, in the order in which they are written, and then the counter as 8 bytes, with the largest part first.
- What comes out are 32 bytes, and only the first 4 are used. They are one whole number from 0 to 4294967295, with the largest part first.
- Every number in the range has exactly the same chance, because the same number of values leads to each one. The 4294967296 values cannot always be split into equal parts, so the few that are left over at the end are refused, and the next hash is used instead. For the lists of a game this almost never happens: for 10 items, about 1 time in 700 million.
- The generator is a rule of the Engine, and not a choice of each language. So the same seed gives the same game in every implementation, and an old seed gives another game if the generator changes.
- Every number in it is smaller than 2^53, so it is exact in every language, also in one where all numbers have decimals.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (T, H, N):** the function returns a selection, a list in random order, one entry of a list, yes or no, a number, a random state or bytes. It can also say that a seed or a random state is `Valid`.
- **Invalid input (I):** the function returns `Invalid` with a reason, for a count outside `1 <= count < size`, or for something that is not a seed or a random state.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

How to read them:

- `When` leaves out the random state. If a case does not name one, every random state gives what `Then` says.
- `Then` says what was chosen. The next random state is only there when the case is about it.
- A case writes a seed as a short number, such as "the seed 5". That is the text of 64 characters that ends in `5` and has only zeros before it. In the same way, the seed 20 ends in `20`. The test cases of every module do the same.
- When a case gives a seed where a random state is needed, it is the first random state of that seed.
- "Many calls" start with the seed 1, and each one uses the random state that the one before returned.
- `S` is the seed `000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f`. Its bytes are the numbers from 0 to 31, so a mistake in their order shows.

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
| T16 | the seed 1 | `nextRandomInteger(1, 10)` | `10`. The next random state has the same seed, and the counter 1 |
| T18 | the seed 5 | `nextRandomInteger(1, 10)` twice, both times with the seed 5 | `4` and the counter 1, both times: nothing is remembered between two calls |
| T19 | the seed 5 | `nextRandomInteger(7, 7)` | `7`, and the counter is 1, as for any other choice |
| T20 | `AlwaysLowest`, and then `AlwaysHighest` | `nextRandomInteger(1, 10)` for each | `1`, and then `10`. The next random state is the same one |
| T21 | the seed 5; `[1, 2, 3]`, `[a, b, c]` and 5 | `pickRandomItems` with `count = 2`, `randomOrderOf`, `pickOneOf` and `isOneTimeIn` | The counter is 2, 3, 1 and 1: one hash for each entry that is drawn, and one for a yes or no |
| T22 | `S`, 64 times `0`, 64 times `f`, `AlwaysLowest` and `AlwaysHighest` | `validateSeed(seed)` for each | `Valid`, all five |
| T23 | `S`, `AlwaysLowest` and `AlwaysHighest` | `firstRandomState(seed)` for each | `{ seed: S, counter: 0 }`, and then the two fixed ones, as they are |
| T24 | the seed 1 with the counter 3 | `nextRandomInteger(1, 3000000000)` | `1068468023`, and the counter is 6. The values for the counters 3 and 4 are 3926365820 and 3733788964. Both are left over, so they are refused, and the one for the counter 5 is used |
| T25 | `S` with the counters 0, 258 and 9007199254740991; `AlwaysLowest`; and `AlwaysHighest` | `validateRandomState(randomState)` for each | `Valid`, all five |
| T26 | `S` with the counter 258; `AlwaysLowest`; and `AlwaysHighest` | `seedOf(randomState)` for each | `S`, and then the two fixed ones, as they are |

### 3.2 The check vectors

Every implementation must get exactly these results, in any language. If one of them is different, the same seed gives another game there.

**From the random state to a hash**

| # | Given | When | Then |
|---|---|---|---|
| H1 | the 3 bytes 97, 98 and 99, which are the text `abc` | `SHA256(bytes)` | `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad`, the published example of SHA-256 |
| H2 | `S` with the counter 0 | `bytesToHash(randomState)` | 40 bytes: the numbers from 0 to 31, and then `0, 0, 0, 0, 0, 0, 0, 0` |
| H3 | `S` with the counter 258 | `bytesToHash(randomState)` | The last 8 bytes are `0, 0, 0, 0, 0, 0, 1, 2`: the largest part is first |
| H4 | `S` with the counter 4294967296 | `bytesToHash(randomState)` | The last 8 bytes are `0, 0, 0, 1, 0, 0, 0, 0`: a counter can need more than 4 bytes |

**From the random state to a value**

`When` is always `randomValueOf(randomState)`. The hash is only here to help to find a mistake.

| # | Given | The hash, in hexadecimal | Then |
|---|---|---|---|
| H5 | `S` with the counter 0 | `a9d6e500293a88bd38cbe213d07ab71f8cb2258552072a01bdf1c40be527f4d0` | 2849432832 |
| H6 | `S` with the counter 1 | `6061c4386d7a1788ba52e2e8b2ee6fe6137644ec75a70bf7042cfd67a1e57bd3` | 1617019960 |
| H7 | `S` with the counter 258 | `c9651fe15985e65a819a4ab80216ab29623d962a7d120b697bc3d25eb60c2c5e` | 3378847713 |
| H8 | `S` with the counter 4294967296 | `2bff74e8daa80f566e165f1b023696f53e0d5031f92b98e75faa83f30b31d035` | 738161896 |
| H9 | the seed 1 with the counter 0 | `2905e7f7863ab6965a31a4af435917c7692a46b13526a0706c2274cab2470adf` | 688252919 |

**From a seed to numbers**

Each call uses the random state that the one before returned.

| # | Given | When | Then |
|---|---|---|---|
| N1 | `S` | `nextRandomInteger(1, 10)` 10 times | 3, 1, 10, 4, 10, 4, 4, 9, 6 and 2. The counter is 10 |
| N2 | `S` | `nextRandomInteger(0, 4294967295)` 3 times | 2849432832, 1617019960 and 1936040059. The counter is 3: with the largest range nothing is left over |
| N3 | the seed 1 | `nextRandomInteger(1, 3000000000)` 6 times | 688252920, 1689221072, 2591467256, 1068468023, 2967833164 and 645393994. The counter after each one is 1, 2, 3, 6, 8 and 10 |
| N4 | many calls | `nextRandomInteger(1, 10)` repeated 10000 times | The sum of the numbers is 55240, and the last one is `3`. The counter is 10000 |
| N5 | many calls | `nextRandomInteger(1, 3000000000)` repeated 1000 times | The sum of the numbers is 1487387749067, and the last one is 2588600805. The counter is 1459, because 459 hashes were refused |

### 3.3 Invalid input

| # | Given | When | Then |
|---|---|---|---|
| I1 | `GlobalItemSet = [1, 3, 9]` | `pickRandomItems(set, 3)` | `Invalid`: count must be smaller than the size of the set |
| I2 | `GlobalItemSet = [1, 3, 9]` | `pickRandomItems(set, 0)` | `Invalid`: count must be at least 1 |
| I3 | `GlobalItemSet = [1, 3, 9]` | `pickRandomItems(set, 4)` | `Invalid`: count must be smaller than the size of the set |
| I4 | 63 times `0`; 65 times `0`; `S` in capital letters; `0x` and 62 times `0`; 63 times `0` and a `g`; a space and 63 times `0`; 64 times `0` and a line break; and an empty text | `validateSeed(seed)` for each | `Invalid`: the seed must be a text of 64 characters, each one from 0 to 9 or from a to f, every time |
| I5 | the whole number 5, a list of 32 bytes, and `none` | `validateSeed(seed)` for each | `Invalid`, with the same reason as in I4 |
| I6 | `S` with the counters -1, 1.5, 9007199254740992, `none`, and the text `3` | `validateRandomState(randomState)` for each | `Invalid`: the counter must be a whole number from 0 to 9007199254740991, every time |
| I7 | `S` on its own; a record with only `S` as its seed; `S` with a counter and one more field; `S` in capital letters with the counter 0; `AlwaysLowest` with the counter 0; the whole number 5; and `none` | `validateRandomState(randomState)` for each | `Invalid`: the random state must have a seed and a counter, every time. A fixed random state has no counter |

### 3.4 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | `[1]` | `pickRandomItems(set, 1)` | `size(itemSet) >= 2` |
| P2 | an empty set | `pickRandomItems(set, 1)` | `size(itemSet) >= 2` |
| P3 | `[1, 1, 3]` | `pickRandomItems(set, 1)` | `no duplicates in itemSet` |
| P4 | an empty list | `pickOneOf(list)` | `list is not empty` |
| P5 | a count of 0 | `isOneTimeIn(0)` | `count >= 1` |
| P6 | a lowest number that is higher than the highest one | `nextRandomInteger(2, 1)` | `low <= high` |
| P7 | a range with more numbers than one value can have | `nextRandomInteger(0, 4294967296)` | `rangeSize <= RandomValueCount` |

## 4. Pseudocode

### The random state

```
RandomValueCount = 4294967296                        # 2^32: how many values the first 4 bytes of a hash can have

MaxCounter = 9007199254740991                        # 2^53 - 1: the largest whole number that is exact in every language

record RandomState  = { seed, counter }
    # seed: the one of the game
    # counter: how many hashes are already used, from 0. The next number comes from the hash with this counter
    #
    # a random state can also be AlwaysLowest or AlwaysHighest, which have no fields
record RandomChoice = { chosen, randomState }
    # chosen: what was chosen, such as a number, an item, a list or a move
    # randomState: the next one, for whoever makes the next choice

function validateSeed(seed):
    if seed is AlwaysLowest or seed is AlwaysHighest:
        return Valid
    if isSeedText(seed) is false:
        return Invalid "the seed must be a text of 64 characters, each one from 0 to 9 or from a to f"
    return Valid

function isSeedText(seed):
    return seed is a text of exactly 64 characters, and every character of seed is one of "0123456789abcdef"

function seedOf(randomState):                        # the seed of the game that this random state belongs to
    if randomState is AlwaysLowest or randomState is AlwaysHighest:
        return randomState
    return randomState.seed

function validateRandomState(randomState):           # one that comes from outside, in a saved game
    if randomState is AlwaysLowest or randomState is AlwaysHighest:
        return Valid
    if randomState is not a record with exactly the fields seed and counter, or isSeedText(randomState.seed) is false:
        return Invalid "the random state must have a seed and a counter"
    if randomState.counter is not a whole number from 0 to MaxCounter:
        return Invalid "the counter must be a whole number from 0 to 9007199254740991"
    return Valid

function firstRandomState(seed):                     # the one that a game starts with
    if seed is AlwaysLowest or seed is AlwaysHighest:
        return seed
    return RandomState { seed, counter: 0 }
```

### The generator

```
function nextRandomInteger(low, high, randomState):  # a whole number from low to high, both included
    assert low <= high
    rangeSize = high - low + 1
    assert rangeSize <= RandomValueCount
    if randomState is AlwaysLowest:
        return RandomChoice { chosen: low, randomState }
    if randomState is AlwaysHighest:
        return RandomChoice { chosen: high, randomState }

    value = randomValueOf(randomState)
    next = copy of randomState with counter: randomState.counter + 1

    leftOver = remainder of RandomValueCount divided by rangeSize
    if value >= RandomValueCount - leftOver:         # with these values, some numbers would have a higher chance
        return nextRandomInteger(low, high, next)    # try again with the next hash
    distance = remainder of value divided by rangeSize
    return RandomChoice { chosen: low + distance, randomState: next }

function randomValueOf(randomState):                 # a whole number from 0 to RandomValueCount - 1
    hash = SHA256(bytesToHash(randomState))          # 32 bytes, each one a number from 0 to 255
    return hash[0] * 16777216 + hash[1] * 65536 + hash[2] * 256 + hash[3]

function bytesToHash(randomState):                   # 40 bytes: the 32 of the seed, and then the 8 of the counter
    seedBytes = empty list
    for index from 0 to 31:
        pair = the characters of randomState.seed at 2 * index and 2 * index + 1
        append the number that pair writes in hexadecimal to seedBytes      # "0a" is 10, and "a0" is 160

    counterBytes = empty list
    rest = randomState.counter
    for index from 1 to 8:                           # from the smallest part of the counter to the largest
        put remainder of rest divided by 256 at the start of counterBytes
        rest = rest divided by 256, rounded down
    return seedBytes followed by counterBytes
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
- `SHA256` is not written here, because it is a published standard. An implementation uses the one of its language or platform, and checks it with H1.
- What goes into SHA-256 always has the same length, and no hash ever leaves this module. So the plain SHA-256 is enough, and nothing has to be added to it.
- Each number uses a new hash, also when only a few of its bits are needed. Keeping the bits left over would be faster, but then the random state would need them too.
- The first 4 bytes can give a number above 2147483647. In a language where whole numbers stop there, the value needs a larger type.
- The counter never runs out: a game uses a few hashes for each move, and `MaxCounter` is far away. It also fits in its 8 bytes.
- The rule `count < size` is in `pickRandomItems`, so no caller can draw a whole set of items with it.
- The two fixed random states are plain data too, so a test uses the same functions as a real game. They are not a text of 64 characters, so no seed can be mistaken for one of them.
