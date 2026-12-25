# Isolated Config: pseudocode

## 1. Responsibility

Let a client test one flow on its own, `final-answer`, `guessing-response` or `guess`: scale its items and players, run it through the other modules, and report the outcome of each scenario.

### Engine rules, and what is only for testing

**Everything in this file is only for testing.** It plays one part of a match on its own, which a real match never does. The engine needs none of it, and these parts must not be copied into the engine:

| Only for testing | In a real match |
|---|---|
| The client chooses a flow, and the scenario ends with it | A player picks an action on each turn, until there is a winner |
| `clientAnswerFor` and `clientGuessFor` receive the sets | A player only gets what `matchSeenBy` gives them (see `match`) |
| In the guessing response flow, position 1 guesses automatically | Every player makes their own guesses |
| An invalid move ends the scenario | Nothing changes, and the same player chooses again |
| The Final Answer flow has no Player Sets, so it needs `validateFinalAnswerConfig` | Every player has a Player Set, and `validateSetSizes` is enough |
| The report shows every set and every full outcome | Players see the Final Answer Set only when there is a winner, and never the Player Set of someone else |

## 2. Domain rules

### Common

- A `ScenarioConfig` has a `flow`: `FinalAnswer`, `GuessingResponse` or `Guess`. One scenario tests one flow only, so a guess and a Final Answer never meet in the same scenario.
- Each flow reads only its own settings.
- `item-distribution` builds the Global Item Set and gives each set its items. The sizes a client can choose are the ones it accepts.
- An invalid config returns `Invalid` with a reason. It is never silently fixed.
- Passing a fixed `randomInteger` makes a scenario reproducible.
- This config reads outcomes only. It does not change the rules of any module.
- The client is position 1, except in the guessing response flow, where it is position 2. The other positions are opponents and act at random.

### Final answer flow

| Setting | Meaning | Valid |
|---|---|---|
| `globalSize` | items in the Global Item Set | at least 3 |
| `finalAnswerSetSize` | items in the Final Answer Set | 1 to `globalSize` - 1 |
| `playerCount` | players | at least 2 |
| `clientAnswerFor` | receives the drawn Final Answer Set, returns the client's final answer | |

- The partition holds the Final Answer Set only. There are no Player Sets.
- Opponents answer with `pickRandomItems` using `finalAnswerSetSize`.
- The client's answer may raise `InvalidFinalAnswer`. The scenario then returns `Invalid` with that reason.

### Guessing response flow and guess flow

Both flows play the same guess. In one the client responds to it, in the other the client makes it.

| Flow | Position 1, the guesser | Position 2, asked first | The other positions |
|---|---|---|---|
| `GuessingResponse` | an opponent who guesses automatically | the client | opponents |
| `Guess` | the client | an opponent | opponents |

| Setting | Meaning |
|---|---|
| `globalSize`, `finalAnswerSetSize`, `playerCount`, `playerSetSize` | the sizes of `item-distribution`, with the same limits. The guess has the size of the Final Answer Set |
| `clientResponseFor` | guessing response flow only: receives the client's Player Set and the guess, returns the client's `Response` |
| `clientGuessFor` | guess flow only: receives the partition, returns the client's guess |

- `item-distribution` draws the Final Answer Set and gives each player a Player Set.
- An automatic guess is random items of the whole Global Item Set, so it may hold the guesser's own items, as a bluff.
- `clientGuessFor` receives every set, so a test can guess the Final Answer Set, the client's own items or another player's item on purpose. In a real match no player sees them.
- An opponent chooses at random among the responses `guessing-response` allows.
- There is one guess per scenario. The scenario finishes after the response: when an item is shown, or when everyone has skipped. Nobody wins or is eliminated.
- The client's move may raise `InvalidGuess` or `InvalidResponse`. The scenario then returns `Invalid` with that reason. After an invalid guess nobody is asked.
- The report has the full `GuessOutcome` and what each player sees of it (see `guess`), so a test can check that the shown item is hidden from the others. A player only gets what they may see.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into kinds, tested differently:

- **Results:** the scenario completes and reports the outcome.
- **Invalid input:** the scenario returns `Invalid` with a reason, for an invalid config or an invalid move from the client. No outcome is reported.
- **Precondition failures:** none. Validation rejects every invalid config before any module is called.
- **Scale runs:** many scenarios at once.

"Valid client" means a `clientResponseFor` that shows the first guessed item in its set, or skips if it holds none.

### 3.1 Final answer flow: results

All with `flow = FinalAnswer`.

| # | Given | When | Then |
|---|---|---|---|
| T1 | `globalSize 10`, `finalAnswerSetSize 3`, `playerCount 4`, `clientAnswerFor` returns the Final Answer Set | `runScenario` | Client is the only `Winner`; the match is over |
| T2 | `globalSize 10`, `finalAnswerSetSize 3`, `playerCount 4`, `clientAnswerFor` returns 3 global items that miss one correct item | `runScenario` | `Completed`; `clientStatus` is `Eliminated`; `winnerPosition` is 2, 3 or 4 |
| T3 | `globalSize 5`, `finalAnswerSetSize 2`, `playerCount 3`, `clientAnswerFor` returns a 2-item answer that misses one correct item | `runScenario` | Client is `Eliminated`; the match ends with exactly one `Winner` (chosen by the opponents) |
| T4 | `globalSize 5`, `finalAnswerSetSize 4`, `playerCount 2`, `clientAnswerFor` returns the Final Answer Set | `runScenario` | Client is `Winner` (largest allowed subset); position 2 stays `Active`; exactly one `Winner` |
| T5 | T1, with `playerSetSize 2` also set | `runScenario` | Same as T1; the partition holds no Player Set |

### 3.2 Final answer flow: invalid input

Every setting a case does not state is valid.

| # | Given | When | Then |
|---|---|---|---|
| I1 | `globalSize 0` | `runScenario` | `Invalid`: global item set must have at least 3 items |
| I2 | `globalSize 2`, `finalAnswerSetSize 1` | `runScenario` | `Invalid`: global item set must have at least 3 items |
| I3 | `globalSize 5`, `finalAnswerSetSize 0` | `runScenario` | `Invalid`: final answer set must not be empty |
| I4 | `globalSize 5`, `finalAnswerSetSize 6` | `runScenario` | `Invalid`: subset must be smaller than the global item set |
| I5 | `globalSize 5`, `finalAnswerSetSize 5` | `runScenario` | `Invalid`: subset must be smaller than the global item set |
| I6 | `globalSize 5`, `finalAnswerSetSize 2`, `playerCount 1` | `runScenario` | `Invalid`: at least 2 players are needed |
| I7 | `globalSize 5`, `finalAnswerSetSize 2`, `playerCount 0` | `runScenario` | `Invalid`: at least 2 players are needed |
| I8 | `globalSize 5`, `finalAnswerSetSize 2`, `playerCount 2`, `clientAnswerFor` returns an empty list | `runScenario` | `Invalid`: empty answer |
| I9 | `globalSize 5`, `finalAnswerSetSize 2`, `playerCount 2`, `clientAnswerFor` returns a list with a duplicate | `runScenario` | `Invalid`: duplicate item |
| I10 | `globalSize 10`, `finalAnswerSetSize 3`, `playerCount 4`, `clientAnswerFor` returns 2 items | `runScenario` | `Invalid`: size differs from the Final Answer Set |
| I11 | `globalSize 10`, `finalAnswerSetSize 3`, `playerCount 4`, `clientAnswerFor` returns 2 correct items and `99` | `runScenario` | `Invalid`: item is not in the global item set |
| I12 | a `flow` that is none of the three | `runScenario` | `Invalid`: unknown flow |

### 3.3 Guessing response flow: results

All with `flow = GuessingResponse` and a valid client unless stated. Position 1 guesses automatically, and the client is position 2.

In sections 3.3 to 3.6 the settings are `globalSize 10`, `finalAnswerSetSize 2`, `playerCount 3` and `playerSetSize 2`, unless stated otherwise. A fixed `randomInteger` distributes the items in order:

- Final Answer Set `[1, 2]`
- Player Sets `[3, 4]` (position 1), `[5, 6]` (position 2) and `[7, 8]` (position 3)
- Remaining Item Set `[9, 10]`

| # | Given (automatic guess) | When | Then |
|---|---|---|---|
| G1 | any, because `randomInteger` is not fixed | `runScenario` | The Final Answer Set and the 3 Player Sets have 2 items each and share nothing; 2 items remain. Position 1 made the guess, and it has 2 items |
| G2 | `[5, 7]` | `runScenario` | The client shows `5`. Position 3 is not asked, although it holds `7` |
| G3 | `[5, 6]` | `runScenario` with a client that shows `5`, then with one that shows `6` | The shown item is the client's choice: `5`, then `6` |
| G4 | `[1, 3]`, from the Final Answer Set and the guesser's own items | `runScenario` | The client and position 3 skip; nothing is shown |
| G6 | `[5, 7]`, with a `clientGuessFor` also set | `runScenario` | Same as G2: each flow reads only its own settings |
| G7 | `[7, 9]` | `runScenario` | The client skips and position 3 shows `7`. Position 1 sees `7`, and the client sees `Hidden` |
| G8 | the smallest game: `globalSize 3`, `finalAnswerSetSize 1`, `playerCount 2`, `playerSetSize 1`, so the sets are `[1]`, `[2]` and `[3]`; guesses `[1]`, `[2]` and `[3]` | `runScenario` for each | The client, the only one asked, skips, skips and shows `3` |

### 3.4 Guessing response flow: invalid input

| # | Given | When | Then |
|---|---|---|---|
| GI1 | `globalSize 2` | `runScenario` | `Invalid`: global item set must have at least 3 items |
| GI2 | `playerCount 1` | `runScenario` | `Invalid`: at least 2 players are needed |
| GI3 | `playerSetSize 0` | `runScenario` | `Invalid`: player set must not be empty |
| GI4 | `globalSize 7`, one item too few for 2 + 3 * 2 | `runScenario` | `Invalid`: not enough items for every set |
| GI5 | `finalAnswerSetSize 0` | `runScenario` | `Invalid`: final answer set must not be empty |
| GI7 | guess `[5, 7]`, the client skips | `runScenario` | `Invalid`: a matching item must be shown |
| GI8 | guess `[5, 7]`, the client shows `99` | `runScenario` | `Invalid`: only a matching item can be shown |
| GI9 | guess `[1, 3]`, the client shows `1` | `runScenario` | `Invalid`: no matching item: the response must be Skip |

### 3.5 Guess flow: results

All with `flow = Guess`. The client is position 1 and holds `[3, 4]`.

| # | Given (the client's guess) | When | Then |
|---|---|---|---|
| C1 | `[5, 7]` | `runScenario` | Position 2 shows `5`. Position 3 is not asked, although it holds `7`. The client sees `5`, and position 3 sees `Hidden` |
| C2 | `[7, 9]` | `runScenario` | Position 2 skips and position 3 shows `7`. The client sees `7`, and position 2 sees `Hidden` |
| C3 | `[1, 2]`, the Final Answer Set | `runScenario` | Both opponents skip and nothing is shown. The scenario is `Completed`, with no winner |
| C4 | `[3, 4]`, the client's own items | `runScenario` | Same as C3, except for the guessed items |
| C5 | the smallest game of G8; guesses `[1]`, `[2]` and `[3]` | `runScenario` for each | Position 2, the only one asked, skips, skips and shows `3` |
| C6 | `[5, 7]`, with a `clientResponseFor` also set | `runScenario` | Same as C1: each flow reads only its own settings |

### 3.6 Guess flow: invalid input

After an invalid guess nobody is asked, and the report has no outcome.

| # | Given | When | Then |
|---|---|---|---|
| CI1 | the settings of GI1 to GI5 | `runScenario` for each | The same reasons: both flows share these checks |
| CI2 | the client guesses `[]` | `runScenario` | `Invalid`: guess must not be empty |
| CI3 | the client guesses `[5, 5]` | `runScenario` | `Invalid`: duplicate item |
| CI4 | the client guesses `[5, 99]` | `runScenario` | `Invalid`: item is not in the global item set |
| CI5 | the client guesses `[5]` | `runScenario` | `Invalid`: size differs from the Final Answer Set |

### 3.7 Scale runs

| # | Given | When | Then |
|---|---|---|---|
| R1 | lists of global sizes, subset sizes and player counts, and a `clientAnswerFor` | `runFinalAnswerScale` | One report row per combination; invalid ones are kept with their reason |
| R2 | R1 with a fixed `randomInteger` | run twice | Identical reports |
| R3 | lists of global sizes, Final Answer Set sizes, player counts and Player Set sizes, and a `clientResponseFor` | `runGuessingResponseScale` | One report row per combination; invalid ones are kept with their reason |
| R4 | R3 with a fixed `randomInteger` | run twice | Identical reports |
| R5 | the lists of R3, and a `clientGuessFor` that always guesses the Final Answer Set | `runGuessScale` | One report row per combination; invalid ones are kept with their reason. Everyone skips in every completed one |
| R6 | R5 with a fixed `randomInteger` | run twice | Identical reports |

## 4. Pseudocode

```
record FinalAnswerConfig      = { flow: FinalAnswer, globalSize, playerCount, finalAnswerSetSize, clientAnswerFor }
record GuessingResponseConfig = { flow: GuessingResponse, globalSize, playerCount, finalAnswerSetSize, playerSetSize, clientResponseFor }
record GuessConfig            = { flow: Guess, globalSize, playerCount, finalAnswerSetSize, playerSetSize, clientGuessFor }
record ScenarioResult         = { status, reason, partition,
                                  clientStatus, winnerPosition,      # final answer flow
                                  outcome, seenBy }                  # guessing response flow and guess flow
    # outcome: the full GuessOutcome, only for the report
    # seenBy: what each player sees of the outcome, from position 1 to N

function runScenario(config, randomInteger):
    if config.flow is FinalAnswer:
        return runFinalAnswerScenario(config, randomInteger)
    if config.flow is GuessingResponse:
        return runGuessingResponseScenario(config, randomInteger)
    if config.flow is Guess:
        return runGuessScenario(config, randomInteger)
    return invalidResult("unknown flow")

function invalidResult(reason):
    return ScenarioResult { status: Invalid, reason }
```

### Final answer flow

```
function validateFinalAnswerConfig(config):
    verdict = validateCommonSizes(config)
    if verdict is Invalid:
        return verdict
    if config.finalAnswerSetSize >= config.globalSize:
        return Invalid "subset must be smaller than the global item set"
    return Valid

function runFinalAnswerScenario(config, randomInteger):
    verdict = validateFinalAnswerConfig(config)
    if verdict is Invalid:
        return invalidResult(verdict.reason)

    globalItemSet = buildGlobalItemSet(config.globalSize)
    finalAnswerSet = drawFinalAnswerSet(globalItemSet, config.finalAnswerSetSize, randomInteger)
    partition = partitionItemSet(globalItemSet, [finalAnswerSet])   # never Invalid: config is valid
    match = startMatch(config.playerCount, [FinalAnswerAction])     # the only main action of this flow

    try:
        match = playNextFinalAnswer(match, partition, config.clientAnswerFor(copy of finalAnswerSet.items), randomInteger)
    catch InvalidFinalAnswer as error:
        return invalidResult(error.reason)

    while isMatchOver(match) is false:
        opponentAnswer = pickRandomItems(globalItemSet, config.finalAnswerSetSize, randomInteger)
        match = playNextFinalAnswer(match, partition, opponentAnswer, randomInteger)

    return ScenarioResult {
        status: Completed,
        partition,
        clientStatus: status of the player at position 1,
        winnerPosition: position of the Winner (always present)
    }

function playNextFinalAnswer(match, partition, finalAnswer, randomInteger):    # of the player whose main turn it is
    chosen = ChosenAction { kind: FinalAnswerAction, move: finalAnswer }
    return submitMove(SequentialMainTurn, match, partition, match.currentPosition, chosen, randomInteger)
```

### Guessing response flow and guess flow

```
function runGuessingResponseScenario(config, randomInteger):
    verdict = validateSetSizes(config)
    if verdict is Invalid:
        return invalidResult(verdict.reason)

    partition = distributeItems(config, randomInteger)
    guess = pickRandomItems(partition.globalItemSet, config.finalAnswerSetSize, randomInteger)    # position 1 guesses automatically
    return playGuess(config, partition, guess, randomInteger)

function runGuessScenario(config, randomInteger):
    verdict = validateSetSizes(config)
    if verdict is Invalid:
        return invalidResult(verdict.reason)

    partition = distributeItems(config, randomInteger)
    guess = config.clientGuessFor(copy of partition)
    return playGuess(config, partition, guess, randomInteger)

function playGuess(config, partition, guess, randomInteger):         # the steps both flows share
    guessAction = startMainAction(GuessAction, 1, false)             # position 1 is always the guesser
    try:
        accepted = acceptGuess(partition, guess)
        required = requiredActions(guessAction, positionsAfter(1, config.playerCount))
        subTurn = startSubTurn(guessAction, accepted, required)
        while isSubTurnOver(subTurn) is false:
            response = nextResponse(subTurn, config, partition, randomInteger)
            subTurn = playChainedAction(subTurn, partition, response)
    catch InvalidGuess or InvalidResponse as error:
        return invalidResult(error.reason)

    outcome = outcomeOfGuess(guessAction, guess, subTurn.required, subTurn.moves)
    return ScenarioResult {
        status: Completed,
        partition,
        outcome,
        seenBy: guessOutcomeSeenBy(outcome, position) for each position from 1 to config.playerCount
    }

function nextResponse(subTurn, config, partition, randomInteger):    # from the client, or at random from an opponent
    position = currentActor(subTurn)
    if config.flow is GuessingResponse and position is equal to 2:   # the client
        clientSet = findSubset(partition, PlayerSet, position)
        return config.clientResponseFor(copy of clientSet.items, copy of subTurn.mainMove)
    return randomChainedMove(subTurn, partition, randomInteger)
```

### Scale runs

```
function runFinalAnswerScale(globalSizes, finalAnswerSetSizes, playerCounts, clientAnswerFor, randomInteger):
    report = empty list
    for each globalSize in globalSizes:
        for each finalAnswerSetSize in finalAnswerSetSizes:
            for each playerCount in playerCounts:
                config = { flow: FinalAnswer, globalSize, playerCount, finalAnswerSetSize, clientAnswerFor }
                append runScenario(config, randomInteger) to report
    return report

function runGuessingResponseScale(globalSizes, finalAnswerSetSizes, playerCounts, playerSetSizes, clientResponseFor, randomInteger):
    clientSettings = { flow: GuessingResponse, clientResponseFor }
    return runEveryCombination(clientSettings, globalSizes, finalAnswerSetSizes, playerCounts, playerSetSizes, randomInteger)

function runGuessScale(globalSizes, finalAnswerSetSizes, playerCounts, playerSetSizes, clientGuessFor, randomInteger):
    clientSettings = { flow: Guess, clientGuessFor }
    return runEveryCombination(clientSettings, globalSizes, finalAnswerSetSizes, playerCounts, playerSetSizes, randomInteger)

function runEveryCombination(clientSettings, globalSizes, finalAnswerSetSizes, playerCounts, playerSetSizes, randomInteger):
    report = empty list
    for each globalSize in globalSizes:
        for each finalAnswerSetSize in finalAnswerSetSizes:
            for each playerCount in playerCounts:
                for each playerSetSize in playerSetSizes:
                    config = copy of clientSettings with globalSize, finalAnswerSetSize, playerCount and playerSetSize added
                    append runScenario(config, randomInteger) to report
    return report
```

Notes:

- Values not listed in a `ScenarioResult` are `none`.
- `startMainAction` and `requiredActions` come from `action`. `GuessAction`, `acceptGuess`, `outcomeOfGuess` and `guessOutcomeSeenBy` come from `guess`, and `FinalAnswerAction` comes from `final-answer`.
- `startMatch` and `isMatchOver` come from `match`, and `submitMove` comes from `turn`. `ChosenAction` comes from `main-turn`, `SequentialMainTurn` and `positionsAfter` come from `sequential-main-turn`, and the sub turn and `randomChainedMove` come from `sub-turn`.
- `validateCommonSizes`, `validateSetSizes`, `buildGlobalItemSet`, `drawFinalAnswerSet` and `distributeItems` come from `item-distribution`.
- Both loops end: a match ends when its `Winner` exists, and a guessing response round ends at the first `Show` or after the last player who must respond.
