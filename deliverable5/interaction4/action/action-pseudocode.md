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

- A player does one main action per turn. If their time runs out first, or if they are away, they lose that turn (see `main-turn`).
- Every action takes exactly one allowed move. Any other move is an error that changes nothing, and the action still needs a move.
- Each module checks its own moves and raises its own error. This module never looks inside a move, so a new kind of action follows these rules without changing them.
- Every error about a move is an `InvalidMove`: that is the generic error, and its contract is to give a reason. The error of a module is more specific and can say more, but it follows the same contract. So whoever plays the moves only has to know `InvalidMove`, and it also understands the errors of a new action.
- Any other error is a mistake in the code of an action. It is never hidden, and never treated as an invalid move.
- Everything about one kind of action is in its own file. `main-turn`, `sub-turn` and `match` only use the functions that the kind gives them, so a new kind needs no change there.
- Which main actions a match has is decided when it starts (see `match`).
- A client can add its own main action, with its own chained action if it needs one. It gives the same functions as the ones of the Engine, and `validateMainAction` checks that nothing is missing.
- Every kind of action has a name, which is a text. In a saved game and in a replay log, the name stands for the action, because its functions cannot be written down (see `snapshot`). So a name never changes, and it is the same in every language. The main actions of a game all have different names (see `game-settings`).
- The moves and the outcomes of an action are plain data: numbers, texts, lists and records, and never a function. A match keeps them, so without this rule a game could not be saved.
- A main action says whether it can end a match: with one of its outcomes, its player wins or is eliminated. An elimination counts, because the last player left wins.
- A main action can also give one of its allowed moves at random, for a bot (see `bot`). A chained action already can, from its allowed moves.
- A chained action does not require another one yet.
- An action always has at least one allowed move. Without one, the game would be stuck.
- A kind of action is always main or always chained. A chained action only comes from the action that requires it.
- A chained action is required from every player except the actor of the action that requires it. Eliminated players are included.
- This module does not decide the order of a sub turn, or when it ends. The turn type gives the order (see `sequential-main-turn`), and each chained action says which of its moves end the sub turn early (see `sub-turn`).
- Active or passive is counted from the allowed moves each time. It is not part of the kind, because the same kind can be either.
- An actor still in the match submits their own move, even in a `PassiveAction`. Only when their time runs out in a chained action, or when they are away, the engine submits one allowed move for them, picked at random (see `turn`).
- An eliminated player can stay and watch, but submits no moves and does no main action. For their chained actions, which today are only guessing responses, the engine submits one allowed move, picked at random.
- The engine never tells the other players whether an action was active or passive, and its speed must not reveal it.
- The automatic win of the last remaining player is not an action, because nobody submits a move.

### Blueprint

A module that defines an action states:

1. Its `ActionKind`: its name, main or chained, and the chained action it requires next, if any.
2. Its move, which moves are allowed, and the error that any other move raises, which is an `InvalidMove`.
3. Whether it is active or passive. If its allowed moves are too many to list, the module says why there are always several.
4. For a main action, `canEndMatch` and five functions: `acceptMainMove`, `outcomeOf`, `statusAfter`, `outcomeSeenBy` and `randomMainMove`. `main-turn` uses the first three functions, `match` the next one, and `bot` the last one, and also `canEndMatch`.
5. For a chained action, three functions: `allowedMoves`, `acceptChainedMove` and `endsSubTurn`. `sub-turn` uses them.

All these functions are rules, also the ones of an action that a client adds. Each one returns its result and changes nothing it receives. Only `randomMainMove` makes a random choice. It uses the random state that it receives, and returns the move together with the next one, as a `RandomChoice` (see `randomness`). It has no random numbers of its own. The Engine cannot check this, because it cannot look inside a function, so it is up to whoever writes the action. A run with `scale-run` helps to find a mistake (see R12 there). That moves and outcomes are plain data is up to them too.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into kinds, tested differently:

- **Results (T):** the function returns an action, a list of actions, a name or a move, or it says that a kind is `Valid`.
- **Invalid input (I):** the function returns `Invalid` with a reason, for a kind that a client wrote and that breaks the blueprint. There are no moves here: each module checks its own.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

The kinds used here are made up, so no case depends on a real action:

- `Ask` = `ActionKind { origin: Main, requires: Reply }`
- `Reply` = `ActionKind { origin: Chained, requires: none }`
- `Declare` = `ActionKind { origin: Main, requires: none }`

The name of each one is the word used here, such as `"Ask"`. Their functions are left out, because they are only used to check that nothing is missing. There, "complete" means that the kind gives everything that the blueprint asks for.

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
| T10 | allowed moves `[a]`, and any random state | `automaticMove(allowedMoves, randomState)` | `a` |
| T11 | allowed moves `[a, b, c]`; `AlwaysLowest`, then `AlwaysHighest` | `automaticMove(allowedMoves, randomState)` for each | `a`, then `c` |
| T12 | allowed moves `[a]`, then `[a, b, c]`, both with the seed 5 | `automaticMove(allowedMoves, randomState)` for each | The next random state is the same for both: the engine takes the same step with one allowed move or several |

**A kind that a client wrote**

`When` is always `validateMainAction(kind)`.

| # | Given | Then |
|---|---|---|
| T13 | `Declare`, complete | `Valid` |
| T14 | `Ask` and its `Reply`, both complete | `Valid` |
| T15 | `Declare`, complete, with `canEndMatch: false` | `Valid`: `false` is an answer, so nothing is missing |

### 3.2 Invalid input

`When` is always `validateMainAction(kind)`.

| # | Given | Then |
|---|---|---|
| I1 | `Reply`, complete | `Invalid`: only a main action can be picked |
| I2 | `Declare` without one of `name`, `canEndMatch`, `acceptMainMove`, `outcomeOf`, `statusAfter`, `outcomeSeenBy` and `randomMainMove`, each one in turn | `Invalid`: the main action is incomplete, every time |
| I3 | `Ask`, complete, that requires `Declare` | `Invalid`: only a chained action can be required |
| I4 | `Ask`, complete, and `Reply` without one of `name`, `allowedMoves`, `acceptChainedMove` and `endsSubTurn`, each one in turn | `Invalid`: the chained action is incomplete, every time |
| I5 | `Ask` that requires `Reply`, and `Reply` that requires another `Reply`, all complete | `Invalid`: a chained action cannot require another one yet |
| I6 | `Declare`, complete, with an empty text as its name, and with the number 7 | `Invalid`: the main action is incomplete, both times. That is not a name |

### 3.3 Precondition failures

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | position 2 is eliminated | `startMainAction(Ask, 2, true)` | `actorIsEliminated is false` |
| P2 | no action requires a `Reply` | `startMainAction(Reply, 2, false)` | `kind.origin is Main` |
| P3 | an action of the kind `ActionKind { origin: Main, requires: Declare }` | `requiredActions(action, positions)` | `action.kind.requires.origin is Chained` |
| P4 | no allowed moves | `activeOrPassive([])` | `size(allowedMoves) >= 1` |
| P5 | no allowed moves | `automaticMove([], randomState)` | `size(allowedMoves) >= 1` |

## 4. Pseudocode

```
error InvalidMove(reason)                        # the generic error about a move. "is an InvalidMove" means: follows its contract

record ActionKind = { name, origin, requires,
                      canEndMatch, acceptMainMove, outcomeOf, statusAfter, outcomeSeenBy, randomMainMove,    # only a main kind gives these
                      allowedMoves, acceptChainedMove, endsSubTurn }                                         # only a chained kind gives these
    # name: a text that is not empty. It stands for this kind in a saved game
    # origin: Main | Chained
    # requires: a chained ActionKind, or none
    #
    # canEndMatch: true when statusAfter can give Winner or Eliminated
    # acceptMainMove(partition, move): the move, or the error of its module if it is not allowed
    # outcomeOf(partition, action, move, required, moves): what the action leads to
    #     required, moves: the chained actions and the PlayerMove of each player who acted; both empty if it requires none
    # statusAfter(outcome): the status of the actor after it. Active when nothing changes
    # outcomeSeenBy(outcome, viewerPosition): the outcome, with Hidden instead of what this player may not know
    # randomMainMove(partition, randomState): a RandomChoice of an allowed move, picked at random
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

function validateMainAction(kind):                # a kind that a client may have written
    if kind.origin is not Main:
        return Invalid "only a main action can be picked"
    if name, canEndMatch, acceptMainMove, outcomeOf, statusAfter, outcomeSeenBy or randomMainMove is missing in kind:
        return Invalid "the main action is incomplete"
    if kind.requires is none:
        return Valid
    return validateChainedAction(kind.requires)

function validateChainedAction(kind):
    if kind.origin is not Chained:
        return Invalid "only a chained action can be required"
    if name, allowedMoves, acceptChainedMove or endsSubTurn is missing in kind:
        return Invalid "the chained action is incomplete"
    if kind.requires is not none:
        return Invalid "a chained action cannot require another one yet"
    return Valid

function activeOrPassive(allowedMoves):
    assert size(allowedMoves) >= 1               # precondition: an action can always be done
    if size(allowedMoves) is equal to 1:
        return PassiveAction
    return ActiveAction

function moveSubmitter(actorIsEliminated):
    if actorIsEliminated:
        return Engine
    return Actor

function automaticMove(allowedMoves, randomState):      # a RandomChoice, for whoever does not choose: a bot, or a player who is eliminated, away or out of time
    assert size(allowedMoves) >= 1               # precondition: an action can always be done
    return pickOneOf(allowedMoves, randomState)
```

Notes:

- `pickOneOf` and `RandomChoice` come from `randomness`.
- `moveSubmitter` does not receive the allowed moves, so being passive never changes who submits.
- `automaticMove` does not ask `activeOrPassive` first. It takes the same step with one allowed move or several, so its speed does not reveal whether there was a choice. If whoever presents the game adds a wait, it must be the same in both cases.
- A kind is a fixed value of the module that defines it, like a name. Its functions are not data of a match.
- The functions of a kind receive every set of items. So a new kind must come from whoever builds the game, not from a player.
- `validateMainAction` only checks that nothing is missing. It cannot check that a function does what it should. A name that is empty, or that is not a text, counts as missing.
- `requiredActions` keeps the order it is given, so a different sub turn order needs no change here.
- The list from `requiredActions` holds everyone who may have to act. A sub turn can end before all of them do.
