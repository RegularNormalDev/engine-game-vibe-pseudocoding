# Guess: pseudocode

## 1. Responsibility

Check the guess a player makes, require the other players to respond to it, and tell each player only what they may know about its outcome.

## 2. Domain rules

### The guess

- A `Guess` is the list of items a player asks the others about. The player who makes it is the guesser.
- A guess is like a Final Answer (see `final-answer`): it is a main action, and its move is a list of items with the same size as the Final Answer Set. The player does not choose the size.
- A guess that is empty, contains a duplicate, contains an item not in the Global Item Set, or does not have the size of the Final Answer Set raises `InvalidGuess`. It changes nothing, and no other player is asked.
- Only the size has to match the Final Answer Set, not the items. The player can choose any items of the Global Item Set, including their own, so they can bluff. Order does not matter.
- The smallest game has 3 items in the Global Item Set (see `item-collection`): one in the Final Answer Set, and one in the Player Set of each of 2 players.
- A guess is always an `ActiveAction`: even in the smallest game, the guesser has 3 guesses to choose from.
- When a bot makes the guess, it picks random items of the whole Global Item Set, so it may bluff too.
- A guess only asks about items, so it never decides the match: nobody wins, loses or is eliminated. A player can guess again on a later turn.
- The guessed items can happen to be the same as the items of the Final Answer Set. The engine does not say so, and everyone skips, as they do whenever no other player holds a guessed item. To win with those items, the player must give them as their Final Answer on a later turn.

### The responses

- A valid guess requires a guessing response from every other player, one at a time. Eliminated players are included: the engine responds for them (see `action`).
- The first shown item ends the sub turn, so a guess gets back one shown item at most. It gets back nothing when everyone skips.
- Everyone skips when no other player holds a guessed item. Such items can be in the Final Answer Set, in the guesser's own Player Set, in the Remaining Item Set, or a mix of them. The engine never says which.
- When everyone skips, the other players cannot tell from that guess alone whether the guesser was bluffing. The guesser knows their own items, so they can deduce more: if they hold none of the guessed items and the Remaining Item Set is empty, those are the items of the Final Answer Set.
- The outcome of a guess exists only when its sub turn is over. It never changes the status of anyone.
- `guessing-response` decides which responses are allowed. The turn type decides their order: today, from the player after the guesser, going around once (see `sequential-main-turn`).

### Who knows what

| What | Who knows it |
|---|---|
| Who guessed, which items, who skipped and who showed an item | everyone, including eliminated players who watch |
| Which item was shown | the guesser and the player who showed it |
| Whether another item could have been shown | only the player who showed it |

- Everyone else sees `Hidden` instead of the shown item.
- When the guess has only 1 item, the others can deduce which item was shown. The engine still hides it.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into three kinds, tested differently:

- **Results (T):** the function returns a guess, a list of actions or an outcome.
- **Invalid input (I):** the function raises `InvalidGuess`. Nothing changes, and no other player is asked.
- **Precondition failures (P):** an `assert` fails. The caller broke the contract; this never happens in a correct game.

In all cases the partition `P` has:

- Global Item Set `[1, 2, ..., 10]`
- Final Answer Set `[1, 2]`
- Player Sets `[3, 4]` (position 1), `[5, 6]` (position 2) and `[7, 8]` (position 3)
- Remaining Item Set `[9, 10]`

`Q` is `P` with a Final Answer Set of 3 items, `[1, 2, 9]`.

`S` is the smallest game: Global Item Set `[1, 2, 3]`, Final Answer Set `[1]`, and Player Sets `[2]` (position 1) and `[3]` (position 2).

The guesser is position 1. The positions are in the order after the guesser, going around once: `[2, 3, 1]`, or `[2, 1]` in `S`. `guessAction` is `GuessAction` by position 1, and `required` is what `requiredActions(guessAction, positions)` returns for it.

### 3.1 Results

**Checks the guess**

| # | Given (guess) | When | Then |
|---|---|---|---|
| T1 | `[5, 7]` | `acceptGuess(P, guess)` | Accepted: items of both other players |
| T2 | `[3, 4]` | `acceptGuess(P, guess)` | Accepted: the guesser's own items, a bluff |
| T3 | `[1, 2]` | `acceptGuess(P, guess)` | Accepted like any other guess, although these are the items of the Final Answer Set |
| T4 | `[3, 4, 7]` | `acceptGuess(Q, guess)` | Accepted: the size follows the Final Answer Set |
| T5 | `[1]`, `[2]` and `[3]` | `acceptGuess(S, guess)` for each, then `activeOrPassive([[1], [2], [3]])` | All accepted; `ActiveAction`, even in the smallest game |

**Asks the others**

| # | Given | When | Then |
|---|---|---|---|
| T6 | position 1 is still in the match | `startMainAction(GuessAction, 1, false)` | `GuessAction` by position 1 |
| T7 | `guessAction` | `requiredActions(guessAction, positions)` | `GuessingResponseAction` by position 2, then by position 3; the guesser is left out |

**Gives the outcome**

Every response in these cases is one that `guessing-response` allows. `When` is always `outcomeOfGuess(guessAction, guess, required, responses)`.

| # | Given (guess) | Given (responses) | Then |
|---|---|---|---|
| T8 | `[5, 7]` | position 2 `Show 5` | Shown `5` by position 2; nobody skipped. Position 3 is not asked, although it holds `7` |
| T9 | `[7, 9]` | position 2 `Skip`, position 3 `Show 7` | Shown `7` by position 3; position 2 skipped |
| T10 | `[7, 9]`, position 3 is eliminated | position 2 `Skip`, position 3 what `automaticMove` chooses from its allowed responses, with any random state | The same outcome as T9 |
| T11 | `[1, 2]` (the same items as the Final Answer Set) | positions 2 and 3 `Skip` | Nothing shown; positions 2 and 3 skipped. Nobody wins |
| T12 | `[3, 4]` (the guesser's own items), `[9, 10]` (the Remaining Item Set) and `[1, 3]` (a mix) | positions 2 and 3 `Skip`, each time | The same outcome as T11, except for the guessed items |
| T19 | in `S`: `[1]` (the Final Answer Set), `[2]` (the guesser's own item) and `[3]` (held by position 2) | position 2, the only other player: `Skip`, `Skip` and `Show 3` | `3` shown by position 2 for the guess `[3]`; nothing shown for the other two |

**Hides the item**

| # | Given | When | Then |
|---|---|---|---|
| T13 | the outcome of T9 | `guessOutcomeSeenBy(outcome, 1)`, the guesser | The shown item is `7` |
| T14 | the outcome of T9 | `guessOutcomeSeenBy(outcome, 3)`, who showed it | The shown item is `7` |
| T15 | the outcome of T9 | `guessOutcomeSeenBy(outcome, 2)`, still in the match or watching | The shown item is `Hidden`. Who guessed, the guess, who skipped and who showed an item are all there |
| T16 | the outcome of T11 | `guessOutcomeSeenBy` for positions 1, 2 and 3 | All see the same: nothing was shown, and nothing is `Hidden` |
| T17 | Final Answer Set `[1]`, guess `[7]`; position 2 `Skip`, position 3 `Show 7` | `guessOutcomeSeenBy(outcome, 2)` | The shown item is `Hidden`, although position 2 can deduce it |
| T18 | guess `[7, 8]`; position 2 `Skip`, position 3 `Show 7`. In one match position 3 holds `[7, 8]`, in another `[7, 9]` | `guessOutcomeSeenBy(outcome, 1)` in both matches | Exactly the same outcome: the guesser does not learn whether position 3 also holds `8` |

**As a main action**

| # | Given | When | Then |
|---|---|---|---|
| T20 | the guess and the responses of T9 | `GuessAction.outcomeOf(P, guessAction, guess, required, responses)` | The same outcome as T9 |
| T21 | the outcomes of T9 and T11 | `GuessAction.statusAfter(outcome)` for each | `Active`: a guess changes no status, also when the items are the same as the Final Answer Set |
| T22 | `AlwaysLowest`, then `AlwaysHighest` | `GuessAction.randomMainMove(P, randomState)` for each | `[1, 2]`, then `[10, 1]`. `acceptGuess` accepts both |
| T23 | `Q`, and any random state | `GuessAction.randomMainMove(Q, randomState)` | 3 different items: the size follows the Final Answer Set |
| T24 | `GuessAction` | `validateMainAction(GuessAction)`, and its `canEndMatch` | `Valid`, and `false`: a match with only guesses would never end |

**In a match**

These cases are played through `main-turn`. "Guesses" means `playMainAction`, and "responds" means `playSubTurnMove`. The others respond in the order after the guesser, going around once. `P4` is `P` with a fourth player, who holds `[9, 10]`, so its Remaining Item Set is empty.

| # | Given | When | Then |
|---|---|---|---|
| M1 | a new match | position 1 guesses `[5, 7]` | A sub turn starts and position 2 must act. No turn is finished yet |
| M2 | M1 | position 2 responds `Show 5` | The sub turn is over. The turn is kept with its outcome, `5` shown by position 2, and everyone is still `Active` |
| M3 | a new match | position 1 guesses `[1, 2]`, the same items as the Final Answer Set, and positions 2 and 3 respond `Skip` | Nothing is shown, and both skipped. The match is not over |
| M5 | position 2 is `Eliminated` | position 1 guesses `[5, 9]` | The engine responds for position 2 at once and shows `5`. The sub turn is already over |
| M6 | position 2 is `Eliminated` | position 1 guesses `[7, 9]` | The engine skips for position 2, and position 3 must act |
| M7 | position 3 is `Eliminated` | position 1 guesses `[7, 9]`, and position 2 responds `Skip` | The engine responds for position 3 and shows `7` |
| M8 | position 2 is `Eliminated`; the random state is `AlwaysLowest` in one match and `AlwaysHighest` in another | position 1 guesses `[5, 6]` | The engine shows `5` in the first match and `6` in the second: it picks at random |
| M9 | `P4`; positions 1 and 2 are `Eliminated`, and it is position 3's turn | position 3 guesses `[5, 1]`, and position 4 responds `Skip` | The engine responds for both: it skips for position 1 and shows `5` for position 2 |
| M16 | `P4` | position 1 guesses `[7, 8]`, position 2 responds `Skip`, and position 3 responds `Show 8` | `8` shown by position 3, and 2 skipped. Position 4 is not asked |
| M17 | `P4` | position 1 guesses `[9, 1]`, positions 2 and 3 respond `Skip`, and position 4 responds `Show 9` | `9` shown by position 4, the last player. 2 and 3 skipped |

### 3.2 Invalid input

| # | Given (guess) | When | Then (error) |
|---|---|---|---|
| I1 | `[]` | `acceptGuess(P, guess)` | `InvalidGuess` (guess must not be empty) |
| I2 | `[3, 3]` | `acceptGuess(P, guess)` | `InvalidGuess` (duplicate item) |
| I3 | `[3, 99]` | `acceptGuess(P, guess)` | `InvalidGuess` (item is not in the global item set) |
| I4 | `[1, 2, ..., 10]` | `acceptGuess(P, guess)` | `InvalidGuess` (guess must be smaller than the global item set) |
| I5 | `[3]` | `acceptGuess(P, guess)` | `InvalidGuess` (size differs from the Final Answer Set) |
| I6 | `[3, 4, 7]` | `acceptGuess(P, guess)` | `InvalidGuess` (size differs from the Final Answer Set) |
| I7 | `[3, 7]` | `acceptGuess(Q, guess)` | `InvalidGuess` (size differs from the Final Answer Set): `Q` needs 3 items |
| I8 | `[3, 99]` | position 1 guesses it in a new match | `InvalidGuess`; no sub turn starts, no turn is kept, and no other player is asked |
| I9 | `[5, 1]` | position 1 guesses it in a new match, and position 2 responds `Skip`, or `Show 1` | `InvalidResponse` (from `guessing-response`); position 2 must still act |

### 3.3 Precondition failures

In P3 to P6, `When` is `outcomeOfGuess(guessAction, guess, required, responses)`.

| # | Given | When | Then (assert fails) |
|---|---|---|---|
| P1 | a partition with no Final Answer Set | `acceptGuess(partition, [3, 7])` | `finalAnswerSet is not none` |
| P2 | position 1 is eliminated | `startMainAction(GuessAction, 1, true)` | `actorIsEliminated is false` (from `action`) |
| P3 | guess `[5, 7]`; position 2 `Show 5`, then position 3 `Show 7` | a second item is shown | `shown is none or shown is the last of responses` |
| P4 | guess `[1, 2]`; only position 2 `Skip` | position 3 has not responded yet | `shown is not none or size(responses) is equal to size(responders)` |
| P5 | guess `[1, 2]`; only position 3 `Skip`, because position 2 is eliminated and was left out | an eliminated player is not asked | `respondedBy is the start of responders, in order` |
| P6 | guess `[3, 4]`; position 2 `Skip`, then position 1 `Show 3` | the guesser responds to their own guess | `respondedBy is the start of responders, in order` |

## 4. Pseudocode

```
GuessAction = ActionKind {
    name: "GuessAction",
    origin: Main,
    requires: GuessingResponseAction,
    canEndMatch: false,
    acceptMainMove: acceptGuess,
    outcomeOf: outcomeOfGuessAction,
    statusAfter: statusAfterGuess,
    outcomeSeenBy: guessOutcomeSeenBy,
    randomMainMove: randomGuess
}

record GuessOutcome = { guesserPosition, guess, skippedBy, shownBy, shownItem }
    # shownBy, shownItem: none when everyone skipped
    # shownItem: Hidden for a player who may not see it

error InvalidGuess(reason) is an InvalidMove

function acceptGuess(partition, guess):
    finalAnswerSet = findSubset(partition, FinalAnswerSet)
    assert finalAnswerSet is not none            # precondition: there is something to guess

    verdict = validateItems(partition.globalItemSet, guess, "guess")
    if verdict is Invalid:
        raise InvalidGuess(verdict.reason)
    if size(guess) is not equal to size(finalAnswerSet.items):
        raise InvalidGuess("size differs from the Final Answer Set")

    return guess

function randomGuess(partition, randomState):      # a RandomChoice of any items of the Global Item Set, like the guess of a player
    finalAnswerSet = findSubset(partition, FinalAnswerSet)
    return pickRandomItems(partition.globalItemSet, size(finalAnswerSet.items), randomState)

function outcomeOfGuessAction(partition, guessAction, guess, required, responses):
    return outcomeOfGuess(guessAction, guess, required, responses)    # the partition is not passed on

function statusAfterGuess(outcome):
    return Active                                # nobody wins, loses or is eliminated

function outcomeOfGuess(guessAction, guess, required, responses):    # responses: a PlayerMove for each Response, in the order given
    responders = actorPosition of each action in required
    respondedBy = position of each of responses
    shown = the first of responses whose move.type is Show, or none

    assert respondedBy is the start of responders, in order          # nobody is left out, and the guesser never responds
    assert shown is none or shown is the last of responses           # one shown item per guess
    assert shown is not none or size(responses) is equal to size(responders)    # the sub turn is over

    outcome = GuessOutcome {
        guesserPosition: guessAction.actorPosition,
        guess: copy of guess,
        skippedBy: position of each of responses whose move.type is Skip,
        shownBy: none,
        shownItem: none
    }
    if shown is not none:
        outcome.shownBy = shown.position
        outcome.shownItem = shown.move.item
    return outcome

function guessOutcomeSeenBy(outcome, viewerPosition):
    if outcome.shownBy is none:
        return outcome                           # nothing to hide
    if viewerPosition is outcome.guesserPosition or viewerPosition is outcome.shownBy:
        return outcome
    return copy of outcome with shownItem: Hidden
```

Notes:

- The other modules use a guess only through what `GuessAction` gives them.
- `findSubset` and `validateItems` come from `item-collection`. `PlayerMove`, `startMainAction`, `requiredActions`, `activeOrPassive`, `automaticMove`, `validateMainAction` and `InvalidMove` come from `action`. `pickRandomItems` comes from `randomness`. `GuessingResponseAction` and `Response` come from `guessing-response`.
- `acceptGuess` and `randomGuess` use only the size of the Final Answer Set, never its items. So this module cannot reveal whether a guess has the items of the Final Answer Set.
- `outcomeOfGuess` does not receive the Player Sets, so an outcome cannot reveal whether another item could have been shown.
- Give a player only what `guessOutcomeSeenBy` returns. The full outcome stays inside the engine.
- Three names are close: `GuessAction` is the action, a `Guess` is its move, and `GuessOutcome` is what it gets back.
