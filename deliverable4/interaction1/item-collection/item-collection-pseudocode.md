# Item Collection: pseudocode

## 1. Responsibility

Define the sets of items in the game and keep every subset a valid part of the Global Item Set that shares no item with another subset.

## 2. Domain rules

### Ubiquitous language

| Set | Meaning | Size |
|---|---|---|
| `GlobalItemSet` | The unique items of the entire game. | at least 3 |
| `ItemSubset` | The generic subset of the Global Item Set, used by any module's process. | 1 to global size - 1 |
| `FinalAnswerSet` | The Final Answer Set: the subset `final-answer` handles. At most one. | 1 to global size - 1 |
| `PlayerSet` | The Player Set: the subset one player holds, for `guessing-response`. At most one per player. | 1 to global size - 1 |
| `RemainingItemSet` | The global items left over after a partition. | 0 to global size - 1 |

The Final Answer Set is a set of items. It is not the `FinalAnswer` that a player submits in `final-answer`.

### Rules

- An `Item` is a plain number. Items are compared by equality, and order does not matter.
- The `GlobalItemSet` has at least 3 items: one for the Final Answer Set, and one for the Player Set of each of 2 players. With only 2 items, at least one player would hold nothing.
- Every item of a subset comes from the `GlobalItemSet` and appears once.
- A subset is never empty and never the whole `GlobalItemSet`.
- Subsets never share an item.
- The subsets plus the `RemainingItemSet` hold every global item exactly once, so their sizes add up to the global size.
- A partition has at least one subset, so the `RemainingItemSet` is never the whole `GlobalItemSet`.
- The `RemainingItemSet` may be empty. It is computed by the partition and never given by the caller.
- A `PlayerSet` belongs to one player, identified by position (see `turn-flow`). No other kind has an owner.
- A new kind of subset follows all these rules without changing them.
- This module takes items as inputs. It does not choose them; drawing at random is `randomness`.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (T):** the function returns a subset, a partition or `none`.
- **Invalid input (I):** the function returns `Invalid` with a reason.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

In all cases `G = [1, 2, 3, 4, 5]`. `FA(items)` is a Final Answer Set and `PL(n, items)` is the `PlayerSet` of position `n`.

### 3.1 Results

| # | Given | When | Then |
|---|---|---|---|
| T1 | `G` | `createSubset(G, FinalAnswerSet, [3])` | Subset with 1 item (smallest size) |
| T2 | `G` | `createSubset(G, FinalAnswerSet, [1, 2, 3, 4])` | Subset with 4 items (largest size, global size - 1) |
| T3 | `G` | `createSubset(G, PlayerSet, [2, 5], 1)` | `PlayerSet` owned by position 1 |
| T4 | `FA([1])`, `PL(1, [2])`, `PL(2, [3])` | `partitionItemSet(G, subsets)` | `remainingItemSet = [4, 5]`; sizes 1 + 1 + 1 + 2 = 5 |
| T5 | `FA([1])`, `PL(1, [2, 3])`, `PL(2, [4, 5])` | `partitionItemSet(G, subsets)` | `remainingItemSet` is empty (no item is left over) |
| T6 | `FA([5, 1])` | `partitionItemSet(G, subsets)` | `remainingItemSet = [2, 3, 4]` (item order does not matter) |
| T7 | one subset of a new kind `Bonus` with `[2]`, and `FA([1])` | `partitionItemSet(G, subsets)` | Accepted; `remainingItemSet = [3, 4, 5]` |
| T8 | `G` and `FA([1])` | `partitionItemSet(G, subsets)` | `G` and the given subsets are unchanged |
| T9 | partition of `FA([1])`, `PL(1, [2])`, `PL(2, [3])` | `findSubset(partition, FinalAnswerSet)` | The subset with `[1]` |
| T10 | same as T9 | `findSubset(partition, PlayerSet, 2)` | The subset with `[3]` |
| T11 | partition of `PL(1, [2])` | `findSubset(partition, FinalAnswerSet)` | `none` |
| T12 | Global Item Set `[1, 2, 3]` (the smallest), with `FA([1])`, `PL(1, [2])`, `PL(2, [3])` | `partitionItemSet([1, 2, 3], subsets)` | Accepted; the Final Answer Set and both players hold one item, and `remainingItemSet` is empty |

### 3.2 Invalid input

| # | Given | When | Then (`Invalid` reason) |
|---|---|---|---|
| I1 | `G` | `createSubset(G, FinalAnswerSet, [])` | subset must not be empty |
| I2 | `G` | `createSubset(G, FinalAnswerSet, [1, 1])` | duplicate item |
| I3 | `G` | `createSubset(G, FinalAnswerSet, [6])` | item is not in the global item set |
| I4 | `G` | `createSubset(G, FinalAnswerSet, [1, 2, 3, 4, 5])` | subset must be smaller than the global item set |
| I5 | `G` | `createSubset(G, PlayerSet, [1])` | a player set needs an owner position |
| I6 | `G` | `createSubset(G, PlayerSet, [1], 0)` | a player set needs an owner position |
| I7 | `G` | `createSubset(G, FinalAnswerSet, [1], 1)` | only a player set has an owner |
| I8 | `G` | `createSubset(G, RemainingItemSet, [1])` | the remaining item set is computed, not created |
| I9 | no subsets | `partitionItemSet(G, [])` | a partition needs at least one subset |
| I10 | `FA([1, 2])`, `PL(1, [2, 3])` | `partitionItemSet(G, subsets)` | subsets share an item |
| I11 | `PL(1, [1])`, `PL(2, [1])` | `partitionItemSet(G, subsets)` | subsets share an item |
| I12 | `FA([1])`, `FA([2])` | `partitionItemSet(G, subsets)` | only one final answer set |
| I13 | `PL(1, [1])`, `PL(1, [2])` | `partitionItemSet(G, subsets)` | only one subset per player |
| I14 | a subset record built by hand with `[9]` | `partitionItemSet(G, subsets)` | item is not in the global item set |

### 3.3 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | `[1, 2]` | `createSubset` or `partitionItemSet` | `size(globalItemSet) >= 3` |
| P2 | `[1, 1, 2]` | `createSubset` or `partitionItemSet` | `no duplicates in globalItemSet` |

## 4. Pseudocode

```
record ItemSubset = { kind, items, ownerPosition }    # kind: FinalAnswerSet | PlayerSet | any later kind
record Partition  = { globalItemSet, subsets, remainingItemSet }

function assertGlobalItemSet(globalItemSet):
    assert size(globalItemSet) >= 3                   # precondition: at least 3 items
    assert no duplicates in globalItemSet             # precondition: it is a set

function createSubset(globalItemSet, kind, items, ownerPosition = none):
    assertGlobalItemSet(globalItemSet)

    if kind is RemainingItemSet:
        return Invalid "the remaining item set is computed, not created"

    verdict = validateItems(globalItemSet, items)
    if verdict is Invalid:
        return verdict

    verdict = validateOwner(kind, ownerPosition)
    if verdict is Invalid:
        return verdict

    return ItemSubset { kind, items: copy of items, ownerPosition }

function validateItems(globalItemSet, items, name = "subset"):    # name: what is being checked, used in reasons
    if size(items) is equal to 0:
        return Invalid name + " must not be empty"
    if items contains a duplicate:
        return Invalid "duplicate item"
    if any item in items is not in globalItemSet:
        return Invalid "item is not in the global item set"
    if size(items) is equal to size(globalItemSet):
        return Invalid name + " must be smaller than the global item set"
    return Valid

function validateOwner(kind, ownerPosition):
    if kind is PlayerSet and (ownerPosition is none or ownerPosition < 1):
        return Invalid "a player set needs an owner position"
    if kind is not PlayerSet and ownerPosition is not none:
        return Invalid "only a player set has an owner"
    return Valid

function partitionItemSet(globalItemSet, subsets):
    assertGlobalItemSet(globalItemSet)

    if size(subsets) is equal to 0:
        return Invalid "a partition needs at least one subset"

    for each subset in subsets:                       # a record may not come from createSubset
        verdict = createSubset(globalItemSet, subset.kind, subset.items, subset.ownerPosition)
        if verdict is Invalid:
            return verdict

    verdict = validateSubsetsTogether(subsets)
    if verdict is Invalid:
        return verdict

    return Partition {
        globalItemSet: copy of globalItemSet,
        subsets: copy of subsets,
        remainingItemSet: computeRemainingItemSet(globalItemSet, subsets)
    }

function validateSubsetsTogether(subsets):
    if any item appears in more than one subset:
        return Invalid "subsets share an item"
    if more than one subset has kind FinalAnswerSet:
        return Invalid "only one final answer set"
    if two PlayerSet subsets have the same ownerPosition:
        return Invalid "only one subset per player"
    return Valid

function computeRemainingItemSet(globalItemSet, subsets):
    return every item of globalItemSet that is in no subset

function findSubset(partition, kind, ownerPosition = none):
    return the subset in partition.subsets with this kind and ownerPosition, or none
```

Notes:

- The size rule of the partition needs no check of its own. Every subset item is a global item, no item is in two subsets, and `remainingItemSet` is exactly the rest, so the sizes always add up to the global size.
- A later kind of subset needs no change here. A limit on how many of a kind can exist is added to `validateSubsetsTogether`.
- The partition does not require a `FinalAnswerSet` or a `PlayerSet`. The module that needs one decides that.
