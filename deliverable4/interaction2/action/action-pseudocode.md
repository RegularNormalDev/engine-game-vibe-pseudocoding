# Action: pseudocode

## 1. Responsibility

Define what every action has in common: who must act, who submits the move, whether there is a choice, and which action is required next.

## 2. Domain rules

### Ubiquitous language

| Term | Meaning |
|---|---|
| Action | One step a player takes to progress the game, such as giving a Final Answer or responding to a guess. |
| Actor | The player who does the action, identified by position. |
| Move | What is submitted for an action: a Final Answer, a Guess or a Response. |
| Allowed move | A move the rules accept at that moment. It may still be incorrect. |
| Main action | An action a player picks on their turn. |
| Chained action | An action that another action requires. It never happens alone. |
| Sub turn | The turns in which the other players do a chained action. The main turn waits. |
| `ActiveAction` | An action with several allowed moves: the actor has a choice. |
| `PassiveAction` | An action with exactly one allowed move: the actor has no choice. |

In "player 1 guesses items 3 and 4", guessing is the action and the two items are the move.

`Active` alone is a player status (see `match`). It says nothing about an action.

### Rules

- A player does one main action per turn. If their time runs out first, they lose that turn (see `main-turn`).
- Every action takes exactly one allowed move. Any other move is an error that changes nothing, and the action still needs a move.
- Each module checks its own moves and raises its own error. This module never looks inside a move, so a new kind of action follows these rules without changing them.
- Everything about one kind of action is in its own module. `main-turn`, `sub-turn` and `match` only use the functions that the kind gives them, so a new kind needs no change there.
- Which main actions a match has is decided when it starts (see `match`).
- An action always has at least one allowed move. Without one, the game would be stuck.
- A kind of action is always main or always chained. A chained action only comes from the action that requires it.
- A chained action is required from every player except the actor of the action that requires it. Eliminated players are included.
- This module does not decide the order of a sub turn, or when it ends. The turn type gives the order (see `sequential-main-turn`), and each chained action says which of its moves end the sub turn early (see `sub-turn`).
- Active or passive is counted from the allowed moves each time. It is not part of the kind, because the same kind can be either.
- An actor still in the match submits their own move, even in a `PassiveAction`. Only when their time runs out in a chained action, the engine submits one allowed move for them, picked at random (see `turn`).
- An eliminated player can stay and watch, but submits no moves and does no main action. For their chained actions, which today are only guessing responses, the engine submits one allowed move, picked at random.
- The engine never tells the other players whether an action was active or passive, and its speed must not reveal it.
- The automatic win of the last remaining player is not an action, because nobody submits a move.

### Blueprint

A module that defines an action states:

1. Its `ActionKind`: main or chained, and the chained action it requires next, if any.
2. Its move, which moves are allowed, and the error that any other move raises.
3. Whether it is active or passive. If its allowed moves are too many to list, the module says why there are always several.
4. For a main action, four functions: `acceptMainMove`, `outcomeOf`, `statusAfter` and `outcomeSeenBy`. `main-turn` uses the first three, and `match` the last one.
5. For a chained action, three functions: `allowedMoves`, `acceptChainedMove` and `endsSubTurn`. `sub-turn` uses them.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into kinds, tested differently:

- **Results (T):** the function returns an action, a list of actions, a name or a move.
- **Invalid input:** none. Each module checks its own moves and raises its own error, such as `InvalidFinalAnswer`.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

The kinds used here are made up, so no case depends on a real action:

- `Ask` = `ActionKind { origin: Main, requires: Reply }`
- `Reply` = `ActionKind { origin: Chained, requires: none }`
- `Declare` = `ActionKind { origin: Main, requires: none }`

Their functions are left out, because this module does not use them.

The moves are `a`, `b` and `c`. The positions are `[3, 1, 2]` unless stated otherwise: the order after position 2, going around once.

### 3.1 Results

**Who acts**

| # | Given | When | Then |
|---|---|---|---|
| T1 | position 2 is still in the match | `startMainAction(Ask, 2, false)` | `Ask` by position 2 |
| T2 | `Ask` by position 2 | `requiredActions(action, positions)` | `Reply` by position 3, then `Reply` by position 1; position 2 is left out |
| T3 | `Ask` by position 1; positions `[2, 1]` (smallest match) | `requiredActions(action, positions)` | `Reply` by position 2 only |
| T4 | `Declare` by position 2 | `requiredActions(action, positions)` | empty: nobody must act next |
| T5 | `Reply` by position 1 | `requiredActions(action, positions)` | empty: the chain ends |

**Active or passive**

| # | Given (allowed moves) | When | Then |
|---|---|---|---|
| T6 | `[a]` | `activeOrPassive(allowedMoves)` | `PassiveAction` |
| T7 | `[a, b]` | `activeOrPassive(allowedMoves)` | `ActiveAction` (smallest choice) |

**Who submits the move**

| # | Given | When | Then |
|---|---|---|---|
| T8 | the actor is still in the match | `moveSubmitter(false)` | `Actor`, whether the action is active or passive |
| T9 | the actor is eliminated | `moveSubmitter(true)` | `Engine` |
| T10 | allowed moves `[a]` | `automaticMove(allowedMoves, randomInteger)` | `a` |
| T11 | allowed moves `[a, b, c]`; `randomInteger` returns the lowest value, then the highest | `automaticMove(allowedMoves, randomInteger)` twice | `a`, then `c` |
| T12 | allowed moves `[a]`, then `[a, b, c]` | `automaticMove(allowedMoves, randomInteger)` for each | `randomInteger` is called exactly once for each: the engine takes the same step with one allowed move or several |

### 3.2 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | position 2 is eliminated | `startMainAction(Ask, 2, true)` | `actorIsEliminated is false` |
| P2 | no action requires a `Reply` | `startMainAction(Reply, 2, false)` | `kind.origin is Main` |
| P3 | an action of the kind `ActionKind { origin: Main, requires: Declare }` | `requiredActions(action, positions)` | `action.kind.requires.origin is Chained` |
| P4 | no allowed moves | `activeOrPassive([])` | `size(allowedMoves) >= 1` |
| P5 | no allowed moves | `automaticMove([], randomInteger)` | `size(allowedMoves) >= 1` |

## 4. Pseudocode

```
record ActionKind = { origin, requires,
                      acceptMainMove, outcomeOf, statusAfter, outcomeSeenBy,    # functions that only a main kind gives
                      allowedMoves, acceptChainedMove, endsSubTurn }            # functions that only a chained kind gives
    # origin: Main | Chained
    # requires: a chained ActionKind, or none
    #
    # acceptMainMove(partition, move): the move, or the error of its module if it is not allowed
    # outcomeOf(partition, action, move, required, moves): what the action leads to
    #     required, moves: the chained actions and the PlayerMove of each player who acted; both empty if it requires none
    # statusAfter(outcome): the status of the actor after it. Active when nothing changes
    # outcomeSeenBy(outcome, viewerPosition): the outcome, with Hidden instead of what this player may not know
    #
    # allowedMoves(partition, position, mainMove): the moves that this player can submit
    # acceptChainedMove(partition, position, mainMove, move): the move, or the error of its module if it is not allowed
    # endsSubTurn(move): true when nobody after this player has to act
    #     mainMove: the move of the main action that requires this one, such as a guess
record Action     = { kind, actorPosition }
record PlayerMove = { position, move }           # a move, and the player it was submitted for

function startMainAction(kind, actorPosition, actorIsEliminated):
    assert kind.origin is Main                   # precondition: a chained action only comes from requiredActions
    assert actorIsEliminated is false            # precondition: an eliminated player does no main action
    return Action { kind, actorPosition }

function requiredActions(action, positions):     # positions: every player in sub turn order, eliminated ones included
    if action.kind.requires is none:
        return empty list
    assert action.kind.requires.origin is Chained    # precondition: a main action is picked, never required

    required = empty list
    for each position in positions:
        if position is not equal to action.actorPosition:
            append Action { kind: action.kind.requires, actorPosition: position } to required
    return required

function activeOrPassive(allowedMoves):
    assert size(allowedMoves) >= 1               # precondition: an action can always be done
    if size(allowedMoves) is equal to 1:
        return PassiveAction
    return ActiveAction

function moveSubmitter(actorIsEliminated):
    if actorIsEliminated:
        return Engine
    return Actor

function automaticMove(allowedMoves, randomInteger):    # for whoever does not choose: the Engine, or an opponent of a config
    assert size(allowedMoves) >= 1               # precondition: an action can always be done
    return allowedMoves[randomInteger(0, size(allowedMoves) - 1)]
```

Notes:

- `moveSubmitter` does not receive the allowed moves, so being passive never changes who submits.
- `automaticMove` does not ask `activeOrPassive` first. It takes the same step with one allowed move or several, so its speed does not reveal whether there was a choice. If whoever presents the game adds a wait, it must be the same in both cases.
- A kind is a fixed value of the module that defines it, like a name. Its functions are not data of a match.
- `requiredActions` keeps the order it is given, so a different sub turn order needs no change here.
- The list from `requiredActions` holds everyone who may have to act. A sub turn can end before all of them do.
