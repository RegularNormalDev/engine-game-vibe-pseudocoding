# Item Distribution: pseudocode

## 1. Responsibility

Distribute the items of a match: draw the Final Answer Set, then give each player a Player Set from the items left.

### What is still to review

| Rule | Where | Still to review |
|---|---|---|
| What the items are | `buildGlobalItemSet` | Plain numbers stand in for the real items |
| Who gets which items | `distributePlayerSets` | Every Player Set has the same size, and nobody holds the items left over |

**Only for testing:** `validateCommonSizes` is a function of its own only because the isolated Final Answer flow of `config` has no Player Sets. Its checks are engine rules, and they can move into `validateSetSizes`.

## 2. Domain rules

The `SetSizes` say how many items go where. The client chooses them (see `game-settings`):

| Size | Meaning | Valid |
|---|---|---|
| `globalSize` | items in the Global Item Set | at least 3 |
| `playerCount` | players | 2 to 8 |
| `finalAnswerSetSize` | items in the Final Answer Set, and so in every guess and Final Answer | at least 1 |
| `playerSetSize` | items in each Player Set, the same for every player | at least 1 |

- All the sets must fit in the Global Item Set: `finalAnswerSetSize + playerCount * playerSetSize <= globalSize`.
- Only the number of players has a maximum. The number of items has none, as long as all the sets fit.
- Sizes that break a rule return `Invalid` with a reason. They are never silently fixed.
- The Global Item Set is `[1, 2, ..., globalSize]`, built with plain numbers.
- The Final Answer Set is drawn first, from the whole Global Item Set. Then each player gets a Player Set from the items left, starting with position 1.
- The items left over are the Remaining Item Set, which may be empty.
- `randomness` picks the items, and `item-collection` creates the sets and the partition.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (T):** the function returns a partition.
- **Invalid input (I):** the function returns `Invalid` with a reason, for sizes that break a rule.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

The sizes are `globalSize 10`, `finalAnswerSetSize 2`, `playerCount 3` and `playerSetSize 2`, unless stated otherwise.

### 3.1 Results

`When` is always `distributeItems(sizes, randomInteger)`.

| # | Given | Then |
|---|---|---|
| T1 | `randomInteger` is not fixed | The Final Answer Set and the 3 Player Sets have 2 items each and share nothing; 2 items remain |
| T2 | `randomInteger` always returns the lowest value | Final Answer Set `[1, 2]`, Player Sets `[3, 4]`, `[5, 6]` and `[7, 8]`, Remaining Item Set `[9, 10]` |
| T3 | `globalSize 8`, just enough for every set | The last player gets the last 2 items, and nothing remains |
| T4 | the smallest game: `globalSize 3`, `finalAnswerSetSize 1`, `playerCount 2`, `playerSetSize 1` | Each of the 3 sets has 1 item, and nothing remains |
| T5 | `randomInteger` is not fixed, 3000 calls | Each item is in the Final Answer Set at least 450 times (about 600 expected), so no item is more likely than another |
| T6 | the largest number of players: `playerCount 8` and `globalSize 18` | Each of the 8 players gets 2 items, and nothing remains |

### 3.2 Invalid input

`When` is always `validateSetSizes(sizes)`.

| # | Given | Then |
|---|---|---|
| I1 | `globalSize 2` | `Invalid`: global item set must have at least 3 items |
| I2 | `playerCount 1` | `Invalid`: at least 2 players are needed |
| I3 | `finalAnswerSetSize 0` | `Invalid`: final answer set must not be empty |
| I4 | `playerSetSize 0` | `Invalid`: player set must not be empty |
| I5 | `globalSize 7`, one item too few for 2 + 3 * 2 | `Invalid`: not enough items for every set |
| I6 | `playerCount 9` and `globalSize 20`, so there are enough items | `Invalid`: at most 8 players can play |

### 3.3 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | the sizes of I5 | `distributeItems` | `validateSetSizes(sizes) is Valid` |
| P2 | `globalSize 2` | `buildGlobalItemSet` | `globalSize >= 3` |

## 4. Pseudocode

```
record SetSizes = { globalSize, finalAnswerSetSize, playerCount, playerSetSize }

MaxPlayers = 8

function validateSetSizes(sizes):
    verdict = validateCommonSizes(sizes)
    if verdict is Invalid:
        return verdict
    if sizes.playerSetSize < 1:
        return Invalid "player set must not be empty"
    if sizes.finalAnswerSetSize + sizes.playerCount * sizes.playerSetSize > sizes.globalSize:
        return Invalid "not enough items for every set"
    return Valid

function validateCommonSizes(sizes):             # what must be true even when there are no Player Sets
    if sizes.playerCount < 2:                    # first, because the global size can come from the number of players
        return Invalid "at least 2 players are needed"
    if sizes.playerCount > MaxPlayers:
        return Invalid "at most 8 players can play"
    if sizes.globalSize < 3:
        return Invalid "global item set must have at least 3 items"
    if sizes.finalAnswerSetSize < 1:
        return Invalid "final answer set must not be empty"
    return Valid

function distributeItems(sizes, randomInteger):
    assert validateSetSizes(sizes) is Valid
    globalItemSet = buildGlobalItemSet(sizes.globalSize)
    finalAnswerSet = drawFinalAnswerSet(globalItemSet, sizes.finalAnswerSetSize, randomInteger)
    itemsLeft = every item of globalItemSet that is not in finalAnswerSet.items
    playerSets = distributePlayerSets(globalItemSet, itemsLeft, sizes.playerCount, sizes.playerSetSize, randomInteger)
    return partitionItemSet(globalItemSet, [finalAnswerSet] followed by playerSets)    # never Invalid: the sizes are valid

function buildGlobalItemSet(globalSize):
    assert globalSize >= 3
    return [1, 2, ..., globalSize]

function drawFinalAnswerSet(globalItemSet, finalAnswerSetSize, randomInteger):
    items = pickRandomItems(globalItemSet, finalAnswerSetSize, randomInteger)
    return createSubset(globalItemSet, FinalAnswerSet, items)

function distributePlayerSets(globalItemSet, itemsLeft, playerCount, playerSetSize, randomInteger):
    pool = copy of itemsLeft
    playerSets = empty list
    for position from 1 to playerCount:
        if playerSetSize is equal to size(pool):
            items = copy of pool             # the last items: nothing left to draw from
        else:
            items = pickRandomItems(pool, playerSetSize, randomInteger)
        append createSubset(globalItemSet, PlayerSet, items, position) to playerSets
        remove items from pool
    return playerSets
```

Notes:

- `setSizesOf` of `game-settings` gives the `SetSizes` of a game. A config has the four sizes among its settings, so it can be passed as the `sizes`.
- `distributePlayerSets` takes the last items directly because `pickRandomItems` never draws a whole set.
- The isolated Final Answer flow has no Player Sets. It uses `validateCommonSizes`, `buildGlobalItemSet` and `drawFinalAnswerSet` on their own.
