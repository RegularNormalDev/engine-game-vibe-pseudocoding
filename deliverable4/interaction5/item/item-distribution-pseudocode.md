# Item Distribution: pseudocode

## 1. Responsibility

Distribute the items of a match: draw the Final Answer Set, then give each player a Player Set from the items left.

### What is still to review

| Rule | Where | Still to review |
|---|---|---|
| What the items are | `buildGlobalItemSet` | Plain numbers stand in for the real items |
| Who gets which items | `distributePlayerSets` | Every Player Set has the same size, and nobody holds the items left over |

## 2. Domain rules

The `SetSizes` say how many items go where. The client chooses them (see `game-settings`):

| Size | Meaning | Valid |
|---|---|---|
| `globalSize` | items in the Global Item Set | at least 3 |
| `playerCount` | players | 2 to 8 |
| `finalAnswerSetSize` | items in the Final Answer Set, and so in every guess and Final Answer | at least 1 |
| `playerSetSize` | items in each Player Set, the same for every player | at least 1 |

- Every player always holds at least 1 item, in every game.
- All the sets must fit in the Global Item Set: `finalAnswerSetSize + playerCount * playerSetSize <= globalSize`.
- Only the number of players has a maximum. The number of items has none, as long as all the sets fit.
- Sizes that break a rule return `Invalid` with a reason. They are never silently fixed.
- The Global Item Set is `[1, 2, ..., globalSize]`, built with plain numbers.
- The Final Answer Set is drawn first, from the whole Global Item Set. Then each player gets a Player Set from the items left, starting with position 1.
- The items left over are the Remaining Item Set, which may be empty.
- `randomness` picks the items, and `item-collection` creates the sets and the partition.
- The items follow from the random state that this module receives. It returns the next one together with the partition, as a `RandomChoice` (see `randomness`).

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (T):** the function returns a partition, and the next random state.
- **Invalid input (I):** the function returns `Invalid` with a reason, for sizes that break a rule.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

The sizes are `globalSize 10`, `finalAnswerSetSize 2`, `playerCount 3` and `playerSetSize 2`, unless stated otherwise.

### 3.1 Results

`When` is always `distributeItems(sizes, randomState)`. If a case does not name a random state, every one gives what `Then` says.

| # | Given | Then |
|---|---|---|
| T1 | the sizes above | The Final Answer Set and the 3 Player Sets have 2 items each and share nothing; 2 items remain |
| T2 | `AlwaysLowest` | Final Answer Set `[1, 2]`, Player Sets `[3, 4]`, `[5, 6]` and `[7, 8]`, Remaining Item Set `[9, 10]` |
| T3 | `globalSize 8`, just enough for every set | The last player gets the last 2 items, and nothing remains |
| T4 | the smallest game: `globalSize 3`, `finalAnswerSetSize 1`, `playerCount 2`, `playerSetSize 1` | Each of the 3 sets has 1 item, and nothing remains |
| T5 | 3000 calls, starting with the seed 1; each one uses the random state that the one before returned | Each item is in the Final Answer Set at least 450 times (about 600 expected), so no item is more likely than another |
| T6 | the largest number of players: `playerCount 8` and `globalSize 18` | Each of the 8 players gets 2 items, and nothing remains |
| T7 | the seed 5, twice | The Final Answer Set is `[6, 5]`, and the Player Sets are `[2, 4]`, `[3, 1]` and `[10, 8]`, both times. The next random state is the same too, and so it is in every language |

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
    if sizes.playerCount < 2:                    # first, because the global size can come from the number of players
        return Invalid "at least 2 players are needed"
    if sizes.playerCount > MaxPlayers:
        return Invalid "at most 8 players can play"
    if sizes.globalSize < 3:
        return Invalid "global item set must have at least 3 items"
    if sizes.finalAnswerSetSize < 1:
        return Invalid "final answer set must not be empty"
    if sizes.playerSetSize < 1:
        return Invalid "player set must not be empty"
    if sizes.finalAnswerSetSize + sizes.playerCount * sizes.playerSetSize > sizes.globalSize:
        return Invalid "not enough items for every set"
    return Valid

function distributeItems(sizes, randomState):                    # a RandomChoice of a partition
    assert validateSetSizes(sizes) is Valid
    globalItemSet = buildGlobalItemSet(sizes.globalSize)
    finalAnswer = drawFinalAnswerSet(globalItemSet, sizes.finalAnswerSetSize, randomState)
    itemsLeft = every item of globalItemSet that is not in finalAnswer.chosen.items
    players = distributePlayerSets(globalItemSet, itemsLeft, sizes.playerCount, sizes.playerSetSize, finalAnswer.randomState)
    partition = partitionItemSet(globalItemSet, [finalAnswer.chosen] followed by players.chosen)    # never Invalid: the sizes are valid
    return RandomChoice { chosen: partition, randomState: players.randomState }

function buildGlobalItemSet(globalSize):
    assert globalSize >= 3
    return [1, 2, ..., globalSize]

function drawFinalAnswerSet(globalItemSet, finalAnswerSetSize, randomState):    # a RandomChoice of the Final Answer Set
    items = pickRandomItems(globalItemSet, finalAnswerSetSize, randomState)
    finalAnswerSet = createSubset(globalItemSet, FinalAnswerSet, items.chosen)
    return RandomChoice { chosen: finalAnswerSet, randomState: items.randomState }

function distributePlayerSets(globalItemSet, itemsLeft, playerCount, playerSetSize, randomState):    # a RandomChoice of a list of Player Sets
    pool = copy of itemsLeft
    playerSets = empty list
    current = randomState
    for position from 1 to playerCount:
        if playerSetSize is equal to size(pool):
            items = RandomChoice { chosen: copy of pool, randomState: current }    # the last items: nothing left to draw from
        else:
            items = pickRandomItems(pool, playerSetSize, current)
        append createSubset(globalItemSet, PlayerSet, items.chosen, position) to playerSets
        remove items.chosen from pool
        current = items.randomState
    return RandomChoice { chosen: playerSets, randomState: current }
```

Notes:

- `setSizesOf` of `game-settings` gives the `SetSizes` of a game. `RandomChoice` and `pickRandomItems` come from `randomness`.
- `distributePlayerSets` takes the last items directly because `pickRandomItems` never draws a whole set.
