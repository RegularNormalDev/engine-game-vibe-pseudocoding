# Guessing Response: pseudocode

## 1. Responsibility

Decide how a player may respond to a guess from the items in their Player Set, and reject any other response.

## 2. Domain rules

- A `Guess` is a list of items. It holds from 1 to global size - 1 items, all distinct and from the global set. Order does not matter.
- A `Guess` is not added to the partition, so it may hold items of any set.
- The `Responder` is the player who answers the guess, identified by position. Their Player Set is in the partition (see `item-collection`).
- The `MatchingItems` are the guessed items that are in the responder's Player Set.
- A `Response` is `{ type, item }`. `type` is `Show` or `Skip`. `item` exists only for `Show`, so only one item can ever be shown.

| Matching items | Allowed response |
|---|---|
| none | `Skip` only |
| one | `Show` that item; skipping is not allowed |
| several | `Show` one of them, chosen by the responder |

- The responder's choice is an input to this module, as the final answer is to `final-answer`.
- This module does not decide who responds, in what order, or who sees the shown item.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (T):** the function returns matching items, allowed responses or a response.
- **Invalid input (I):** the function raises `InvalidGuess` or `InvalidResponse`. Nothing changes.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

In all cases the partition `P` has:

- global set `[1, 2, 3, 4, 5, 6, 7, 8]`
- Final Answer Set `[1, 2]`
- Player Set of position 1: `[3, 4, 5]`
- Player Set of position 2: `[6]`
- Remaining Set `[7, 8]`

The responder is position 1 unless stated otherwise.

### 3.1 Results

| # | Given (guess) | When | Then |
|---|---|---|---|
| T1 | `[1, 7]` | `allowedResponses(matchingItems(P, 1, guess))` | `[Skip]` (no match) |
| T2 | `[1, 7]` | `acceptResponse` with `Skip` | `Skip` |
| T3 | `[1, 4]` | `allowedResponses(...)` | `[Show 4]` (one match, no `Skip`) |
| T4 | `[1, 4]` | `acceptResponse` with `Show 4` | `Show 4` |
| T5 | `[3, 4, 7]` | `allowedResponses(...)` | `Show 3` and `Show 4`, no `Skip` |
| T6 | `[3, 4, 7]` | `acceptResponse` with `Show 3`, then again with `Show 4` | Both accepted |
| T7 | `[4, 7, 3]` | `matchingItems(P, 1, guess)` | `3` and `4` (guess order does not matter) |
| T8 | `[5]` | `acceptResponse` with `Show 5` | `Show 5` (smallest guess) |
| T9 | `[1, 2, 3, 4, 5, 6, 7]` | `matchingItems(P, 1, guess)` | `3`, `4`, `5` (largest guess, size - 1) |
| T10 | `[1, 2, 6]` | `matchingItems(P, 1, guess)` | empty (Final Answer Set and other players' items do not count) |
| T11 | `[1, 2, 6]` | `matchingItems(P, 2, guess)` | `6` |
| T12 | `[3, 4]` | `acceptResponse` with `Show 3` | The partition is unchanged |

### 3.2 Invalid input

| # | Given (guess) | When | Then (error) |
|---|---|---|---|
| I1 | `[]` | `matchingItems(P, 1, guess)` | `InvalidGuess` (guess must not be empty) |
| I2 | `[3, 3]` | `matchingItems(P, 1, guess)` | `InvalidGuess` (duplicate item) |
| I3 | `[3, 99]` | `matchingItems(P, 1, guess)` | `InvalidGuess` (item is not in the global set) |
| I4 | `[1, 2, 3, 4, 5, 6, 7, 8]` | `matchingItems(P, 1, guess)` | `InvalidGuess` (guess must be smaller than the global set) |
| I5 | `[1, 4]` | `acceptResponse` with `Skip` | `InvalidResponse` (a matching item must be shown) |
| I6 | `[3, 4]` | `acceptResponse` with `Skip` | `InvalidResponse` (a matching item must be shown) |
| I7 | `[1, 7]` | `acceptResponse` with `Show 7` | `InvalidResponse` (no matching item: the response must be `Skip`) |
| I8 | `[1, 4]` | `acceptResponse` with `Show 3` | `InvalidResponse` (only a matching item can be shown): held, but not guessed |
| I9 | `[1, 4]` | `acceptResponse` with `Show 1` | `InvalidResponse` (only a matching item can be shown): guessed, but not held |

### 3.3 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | responder is position 3, which has no Player Set | `matchingItems(P, 3, [1])` | `playerSet is not none` |

## 4. Pseudocode

```
record Response = { type, item }        # type: Show | Skip; item only for Show

error InvalidGuess(reason)
error InvalidResponse(reason)

function matchingItems(partition, responderPosition, guess):
    playerSet = findSubset(partition, PlayerSet, responderPosition)
    assert playerSet is not none                 # precondition: the responder holds a set

    # a guess follows the same item rules as a subset
    verdict = validateItems(partition.globalItemSet, guess, "guess")
    if verdict is Invalid:
        raise InvalidGuess(verdict.reason)

    return every item of guess that is in playerSet.items

function allowedResponses(matching):
    if size(matching) is equal to 0:
        return [ Response { type: Skip } ]
    return one Response { type: Show, item } for each item in matching

function acceptResponse(partition, responderPosition, guess, response):
    matching = matchingItems(partition, responderPosition, guess)

    if response is in allowedResponses(matching):
        return response

    if size(matching) is equal to 0:
        raise InvalidResponse("no matching item: the response must be Skip")
    if response.type is Skip:
        raise InvalidResponse("a matching item must be shown")
    raise InvalidResponse("only a matching item can be shown")
```

Notes:

- `findSubset` and `validateItems` come from `item-collection`.
- When there is exactly one match, `allowedResponses` has one entry, so the responder has no choice.
- The module never changes the partition.

## 5. As an action

Responding to a guess is an action (see `action`). This section fills in its blueprint. No rule above changes.

### Domain rules

- It is a chained action: it only happens because a guess requires it, and it requires nothing next. The guess action itself is not built yet.
- Its move is the `Response`. The allowed moves are the ones `allowedResponses` returns. Any other raises `InvalidResponse`.
- It is active or passive, depending on the matching items:

| Matching items | Allowed moves | Action |
|---|---|---|
| none | `Skip` | `PassiveAction` |
| one | `Show` that item | `PassiveAction` |
| several | `Show` any one of them | `ActiveAction` |

- An eliminated player still responds, because they still hold items the others need to rule out. The engine submits the response for them.
- The others must not learn that a shown item was the only option. A `Skip` hides nothing, because it already tells them that the responder holds none of the guessed items.

### Test cases (given / when / then)

Same partition `P` and responder as section 3: position 1, who holds `[3, 4, 5]`. `allowed` stands for `allowedResponses(matchingItems(P, 1, guess))`.

**Results**

| # | Given (guess) | When | Then |
|---|---|---|---|
| A1 | `[1, 7]` (no matching item) | `activeOrPassive(allowed)` | `PassiveAction`: only `Skip` |
| A2 | `[1, 4]` (one matching item) | `activeOrPassive(allowed)` | `PassiveAction`: only `Show 4` |
| A3 | `[3, 4, 7]` (two matching items) | `activeOrPassive(allowed)` | `ActiveAction`: `Show 3` or `Show 4` |
| A4 | `[1, 7]`, the responder is eliminated | `automaticMove(allowed, randomInteger)` | `Skip` |
| A5 | `[1, 4]`, the responder is eliminated | `automaticMove(allowed, randomInteger)` | `Show 4` |
| A6 | `[3, 4, 7]`, the responder is eliminated; `randomInteger` returns the lowest value, then the highest | `automaticMove(allowed, randomInteger)` twice | `Show 3`, then `Show 4` |
| A7 | the responses of A4, A5 and A6, each with its guess | `acceptResponse` | All accepted: the engine only submits allowed moves |
| A8 | a response by position 2, positions `[1, 2]` | `requiredActions(action, positions)` | empty: nobody must act next |

**Precondition failures**

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P2 | nobody made a guess | `startMainAction(GuessingResponseAction, 1, false)` | `kind.origin is Main` (from `action`) |

### Pseudocode

```
GuessingResponseAction = ActionKind { origin: Chained, requires: none }
```

Notes:

- `startMainAction`, `requiredActions`, `activeOrPassive` and `automaticMove` come from `action`.
