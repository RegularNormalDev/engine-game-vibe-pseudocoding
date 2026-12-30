# Guessing Response: pseudocode

## 1. Responsibility

Decide how a player may respond to a guess from the items in their Player Set, and reject any other response.

## 2. Domain rules

- A `Guess` is the list of items the responder is asked about. `guess` checks it before any response is required, so this module does not check it again. Order does not matter.
- A `Guess` is not added to the partition, so it may hold items of any set.
- The `Responder` is the player who responds to the guess, identified by position. Their Player Set is in the partition (see `item-collection`).
- The `MatchingItems` are the guessed items that are in the responder's Player Set.
- A `Response` is `{ type, item }`. `type` is `Show` or `Skip`. `item` exists only for `Show`, so only one item can ever be shown.

| Matching items | Allowed response |
|---|---|
| none | `Skip` only |
| one | `Show` that item; skipping is not allowed |
| several | `Show` one of them, chosen by the responder |

- The responder's choice is an input to this module, as the final answer is to `final-answer`.
- This module does not decide who responds or who sees the shown item (see `guess`), or in what order players respond (see `sequential-main-turn`).

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (T):** the function returns matching items, allowed responses or a response.
- **Invalid input (I):** the function raises `InvalidResponse`. Nothing changes.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

In all cases the partition `P` has:

- Global Item Set `[1, 2, 3, 4, 5, 6, 7, 8]`
- Final Answer Set `[1, 2]`
- Player Set of position 1: `[3, 4, 5]`
- Player Set of position 2: `[6]`
- Remaining Item Set `[7, 8]`

The responder is position 1 unless stated otherwise. Every guess has 2 items, the size of the Final Answer Set.

### 3.1 Results

| # | Given (guess) | When | Then |
|---|---|---|---|
| T1 | `[1, 7]` | `allowedResponses(matchingItems(P, 1, guess))` | `[Skip]` (no match) |
| T2 | `[1, 7]` | `acceptResponse` with `Skip` | `Skip` |
| T3 | `[1, 4]` | `allowedResponses(...)` | `[Show 4]` (one match, no `Skip`) |
| T4 | `[1, 4]` | `acceptResponse` with `Show 4` | `Show 4` |
| T5 | `[3, 4]` | `allowedResponses(...)` | `Show 3` and `Show 4`, no `Skip` |
| T6 | `[3, 4]` | `acceptResponse` with `Show 3`, then again with `Show 4` | Both accepted |
| T7 | `[4, 3]` | `matchingItems(P, 1, guess)` | `3` and `4` (guess order does not matter) |
| T10 | `[1, 6]` | `matchingItems(P, 1, guess)` | empty (Final Answer Set and other players' items do not count) |
| T11 | `[1, 6]` | `matchingItems(P, 2, guess)` | `6` |
| T12 | `[3, 4]` | `acceptResponse` with `Show 3` | The partition is unchanged |

### 3.2 Invalid input

| # | Given (guess) | When | Then (error) |
|---|---|---|---|
| I5 | `[1, 4]` | `acceptResponse` with `Skip` | `InvalidResponse` (a matching item must be shown) |
| I6 | `[3, 4]` | `acceptResponse` with `Skip` | `InvalidResponse` (a matching item must be shown) |
| I7 | `[1, 7]` | `acceptResponse` with `Show 7` | `InvalidResponse` (no matching item: the response must be `Skip`) |
| I8 | `[1, 4]` | `acceptResponse` with `Show 3` | `InvalidResponse` (only a matching item can be shown): held, but not guessed |
| I9 | `[1, 4]` | `acceptResponse` with `Show 1` | `InvalidResponse` (only a matching item can be shown): guessed, but not held |

### 3.3 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | responder is position 3, which has no Player Set | `matchingItems(P, 3, [1, 7])` | `playerSet is not none` |

## 4. Pseudocode

```
record Response = { type, item }        # type: Show | Skip; item only for Show

error InvalidResponse(reason) is an InvalidMove

function matchingItems(partition, responderPosition, guess):
    playerSet = findSubset(partition, PlayerSet, responderPosition)
    assert playerSet is not none                 # precondition: the responder holds a set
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

- `findSubset` comes from `item-collection`, and `InvalidMove` comes from `action`.
- The guess is an input that `guess` has already accepted, so a bad guess never gets here.
- When there is exactly one match, `allowedResponses` has one entry, so the responder has no choice.
- The module never changes the partition.

## 5. As an action

Responding to a guess is an action (see `action`). This section fills in its blueprint. No rule above changes.

### Domain rules

- It is a chained action: it only happens because a guess requires it (see `guess`), and it requires nothing next.
- Its move is the `Response`. The allowed moves are the ones `allowedResponses` returns. Any other raises `InvalidResponse`.
- It is active or passive, depending on the matching items:

| Matching items | Allowed moves | Action |
|---|---|---|
| none | `Skip` | `PassiveAction` |
| one | `Show` that item | `PassiveAction` |
| several | `Show` any one of them | `ActiveAction` |

- A `Show` ends the sub turn, so the players after the responder are not asked. After a `Skip`, the next one is.
- An eliminated player still responds, because they still hold items the others need to rule out. The engine submits the response for them.
- The others must not learn that a shown item was the only option. A `Skip` hides nothing, because it already tells them that the responder holds none of the guessed items.

### Test cases (given / when / then)

Same partition `P` and responder as section 3: position 1, who holds `[3, 4, 5]`. `allowed` stands for `allowedResponses(matchingItems(P, 1, guess))`.

**Results**

| # | Given (guess) | When | Then |
|---|---|---|---|
| A1 | `[1, 7]` (no matching item) | `activeOrPassive(allowed)` | `PassiveAction`: only `Skip` |
| A2 | `[1, 4]` (one matching item) | `activeOrPassive(allowed)` | `PassiveAction`: only `Show 4` |
| A3 | `[3, 4]` (two matching items) | `activeOrPassive(allowed)` | `ActiveAction`: `Show 3` or `Show 4` |
| A4 | `[1, 7]`, the responder is eliminated | `automaticMove(allowed, randomState)`, with any random state | `Skip` |
| A5 | `[1, 4]`, the responder is eliminated | `automaticMove(allowed, randomState)`, with any random state | `Show 4` |
| A6 | `[3, 4]`, the responder is eliminated; `AlwaysLowest`, then `AlwaysHighest` | `automaticMove(allowed, randomState)` for each | `Show 3`, then `Show 4` |
| A7 | the responses of A4, A5 and A6, each with its guess | `acceptResponse` | All accepted: the engine only submits allowed moves |
| A8 | a response by position 2, positions `[1, 2]` | `requiredActions(action, positions)` | empty: nobody must act next |
| A9 | `[1, 7]`, `[1, 4]` and `[3, 4]` | `GuessingResponseAction.allowedMoves(P, 1, guess)` for each | The same as `allowed`: only `Skip`, only `Show 4`, and `Show 3` or `Show 4` |
| A10 | the responses `Show 4` and `Skip` | `GuessingResponseAction.endsSubTurn(response)` for each | true, and then false |

**Invalid input**

| # | Given (guess) | When | Then (error) |
|---|---|---|---|
| I10 | `[1, 4]` | `GuessingResponseAction.acceptChainedMove(P, 1, guess, Skip)` | `InvalidResponse` (a matching item must be shown), as in I5 |

**Precondition failures**

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P2 | nobody made a guess | `startMainAction(GuessingResponseAction, 1, false)` | `kind.origin is Main` (from `action`) |

### Pseudocode

```
GuessingResponseAction = ActionKind {
    name: "GuessingResponseAction",
    origin: Chained,
    requires: none,
    allowedMoves: allowedResponsesFor,
    acceptChainedMove: acceptResponse,
    endsSubTurn: isItemShown
}

function allowedResponsesFor(partition, responderPosition, guess):
    return allowedResponses(matchingItems(partition, responderPosition, guess))

function isItemShown(response):
    return response.type is Show
```

Notes:

- `sub-turn` runs the responses through these three functions, so it holds no rule about guesses.
- `startMainAction`, `requiredActions`, `activeOrPassive` and `automaticMove` come from `action`.
