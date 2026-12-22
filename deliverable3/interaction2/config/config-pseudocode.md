# Config: pseudocode

## 1. Responsibility

Let a client choose one flow, `final-answer` or `guessing-response`, scale its items and players, run it through the other modules, and report the outcome of each scenario.

This exists for delivery and testing. It may be refactored or removed later.

## 2. Domain rules

### Common

- A `ScenarioConfig` has a `flow`: `FinalAnswer` or `GuessingResponse`. One scenario tests one flow only.
- Each flow reads only its own settings.
- The global set is `[1, 2, ..., globalSize]`, built with plain numbers.
- An invalid config returns `Invalid` with a reason. It is never silently fixed.
- Passing a fixed `randomInteger` makes a scenario reproducible.
- This module reads outcomes only. It does not change the rules of any module.
- Position 1 is the client. Positions 2 to N are opponents and act at random.

### Final answer flow

| Setting | Meaning | Valid |
|---|---|---|
| `globalSize` | items in the global set | at least 3 |
| `finalAnswerSetSize` | items in the Final Answer Set | 1 to `globalSize` - 1 |
| `playerCount` | players | at least 2 |
| `clientAnswerFor` | receives the drawn Final Answer Set, returns the client's final answer | |

- The partition holds the Final Answer Set only. No Player Set is dealt.
- Opponents answer with `pickRandomItems` using `finalAnswerSetSize`.
- The client's answer may raise `InvalidFinalAnswer`. The scenario then returns `Invalid` with that reason.

### Guessing response flow

| Setting | Meaning | Valid |
|---|---|---|
| `globalSize` | items in the global set | at least 3 |
| `playerCount` | players | at least 2 |
| `playerSetSize` | items in each Player Set, the same for every player | at least 1, and `playerCount * playerSetSize <= globalSize` |
| `guessSize` | items in the guess | 1 to `globalSize` - 1 |
| `clientResponseFor` | receives the client's Player Set and the guess, returns the client's `Response` | |

- The partition holds one `PlayerSet` per player, dealt at random. No Final Answer Set exists. Items not dealt are the Remaining Set, which may be empty.
- The guess is `guessSize` random items of the global set. It may hold items of any Player Set or of the Remaining Set.
- An opponent chooses at random among the responses `guessing-response` allows.
- The client's response may raise `InvalidResponse`. The scenario then returns `Invalid` with that reason.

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
| T5 | T1, with `playerSetSize 2` and `guessSize 3` also set | `runScenario` | Same as T1; the partition holds no Player Set |

### 3.2 Final answer flow: invalid input

| # | Given | When | Then |
|---|---|---|---|
| I1 | `globalSize 0` | `runScenario` | `Invalid`: global set must have at least 3 items |
| I2 | `globalSize 2`, `finalAnswerSetSize 1` | `runScenario` | `Invalid`: global set must have at least 3 items |
| I3 | `globalSize 5`, `finalAnswerSetSize 0` | `runScenario` | `Invalid`: final answer set must not be empty |
| I4 | `globalSize 5`, `finalAnswerSetSize 6` | `runScenario` | `Invalid`: subset must be smaller than the global set |
| I5 | `globalSize 5`, `finalAnswerSetSize 5` | `runScenario` | `Invalid`: subset must be smaller than the global set |
| I6 | `globalSize 5`, `finalAnswerSetSize 2`, `playerCount 1` | `runScenario` | `Invalid`: at least 2 players are needed |
| I7 | `globalSize 5`, `finalAnswerSetSize 2`, `playerCount 0` | `runScenario` | `Invalid`: at least 2 players are needed |
| I8 | `globalSize 5`, `finalAnswerSetSize 2`, `playerCount 2`, `clientAnswerFor` returns an empty list | `runScenario` | `Invalid`: empty answer |
| I9 | `globalSize 5`, `finalAnswerSetSize 2`, `playerCount 2`, `clientAnswerFor` returns a list with a duplicate | `runScenario` | `Invalid`: duplicate item |
| I10 | `globalSize 10`, `finalAnswerSetSize 3`, `playerCount 4`, `clientAnswerFor` returns 2 items | `runScenario` | `Invalid`: size differs from the Final Answer Set |
| I11 | `globalSize 10`, `finalAnswerSetSize 3`, `playerCount 4`, `clientAnswerFor` returns 2 correct items and `99` | `runScenario` | `Invalid`: item is not in the global set |
| I12 | a `flow` that is neither of the two | `runScenario` | `Invalid`: unknown flow |

### 3.3 Guessing response flow: results

All with `flow = GuessingResponse` and a valid client unless stated.

| # | Given | When | Then |
|---|---|---|---|
| G1 | `globalSize 10`, `playerCount 3`, `playerSetSize 3`, `guessSize 3` | `runScenario` | 3 Player Sets of 3 items that share nothing; 1 item remains; no Final Answer Set |
| G2 | `globalSize 6`, `playerCount 3`, `playerSetSize 2`, `guessSize 1` | `runScenario` | All items dealt; the one player holding the guessed item shows it |
| G3 | `globalSize 6`, `playerCount 2`, `playerSetSize 3`, `guessSize 5` | `runScenario` | The client holds at least 2 guessed items; shown by position 1; the shown item is the client's choice |
| G4 | `globalSize 20`, `playerCount 2`, `playerSetSize 1`, `guessSize 1`; `randomInteger` returns the lowest value twice, then the highest | `runScenario` | Sets are `[1]` and `[2]`, guess is `[20]`; both skip; nothing shown |
| G5 | `globalSize 10`, `playerCount 2`, `playerSetSize 1`, `guessSize 9` | `runScenario` | An item is shown (only 1 item is left out of the guess, so at least one player holds a guessed item) |
| G6 | G1, with `finalAnswerSetSize 20` also set | `runScenario` | Completed; the final answer settings are ignored |
| G7 | `globalSize 20`, `playerCount 2`, `playerSetSize 1`, `guessSize 1`; `randomInteger` returns `0`, `0`, `1`, `0` in that order | `runScenario` | Sets are `[1]` and `[2]`, guess is `[2]`; position 1 skips; position 2 shows `2`; `shownBy` is 2 |
| G8 | `globalSize 3`, `playerCount 2`, `playerSetSize 1`, `guessSize 1` (the smallest global set) | `runScenario` | Completed; each player holds 1 item and 1 item remains |

### 3.4 Guessing response flow: invalid input

| # | Given | When | Then |
|---|---|---|---|
| GI1 | `globalSize 2` | `runScenario` | `Invalid`: global set must have at least 3 items |
| GI2 | `playerCount 1` | `runScenario` | `Invalid`: at least 2 players are needed |
| GI3 | `playerSetSize 0` | `runScenario` | `Invalid`: player set must not be empty |
| GI4 | `globalSize 5`, `playerCount 3`, `playerSetSize 2` | `runScenario` | `Invalid`: not enough items to deal every player set |
| GI5 | `guessSize 0` | `runScenario` | `Invalid`: guess must not be empty |
| GI6 | `globalSize 5`, `guessSize 5` | `runScenario` | `Invalid`: guess must be smaller than the global set |
| GI7 | G3, client skips | `runScenario` | `Invalid`: a matching item must be shown |
| GI8 | G3, client shows `99` | `runScenario` | `Invalid`: only a matching item can be shown |
| GI9 | G4, client shows `1` | `runScenario` | `Invalid`: no matching item: the response must be Skip |

In sections 3.2 and 3.4, every setting a case does not state is valid.

### 3.5 Scale runs

| # | Given | When | Then |
|---|---|---|---|
| R1 | lists of global sizes, subset sizes and player counts, and a `clientAnswerFor` | `runFinalAnswerScale` | One report row per combination; invalid ones are kept with their reason |
| R2 | R1 with a fixed `randomInteger` | run twice | Identical reports |
| R3 | lists of global sizes, player counts, Player Set sizes and guess sizes, and a `clientResponseFor` | `runGuessingResponseScale` | One report row per combination; invalid ones are kept with their reason |
| R4 | R3 with a fixed `randomInteger` | run twice | Identical reports |

## 4. Pseudocode

```
record FinalAnswerConfig = { flow: FinalAnswer, globalSize, playerCount, finalAnswerSetSize, clientAnswerFor }
record GuessingResponseConfig    = { flow: GuessingResponse, globalSize, playerCount, playerSetSize, guessSize, clientResponseFor }
record ScenarioResult    = { status, reason, partition,
                             clientStatus, winnerPosition,        # final answer flow
                             guess, shownBy, shownItem }          # guessing response flow

function runScenario(config, randomInteger):
    if config.flow is FinalAnswer:
        return runFinalAnswerScenario(config, randomInteger)
    if config.flow is GuessingResponse:
        return runGuessingResponseScenario(config, randomInteger)
    return invalidResult("unknown flow")

function invalidResult(reason):
    return ScenarioResult { status: Invalid, reason }

function buildGlobalItemSet(globalSize):
    assert globalSize >= 3
    return [1, 2, ..., globalSize]

function validateCommonSettings(config):
    if config.globalSize < 3:
        return Invalid "global set must have at least 3 items"
    if config.playerCount < 2:
        return Invalid "at least 2 players are needed"
    return Valid
```

### Final answer flow

```
function validateFinalAnswerConfig(config):
    verdict = validateCommonSettings(config)
    if verdict is Invalid:
        return verdict
    if config.finalAnswerSetSize < 1:
        return Invalid "final answer set must not be empty"
    if config.finalAnswerSetSize >= config.globalSize:
        return Invalid "subset must be smaller than the global set"
    return Valid

function runFinalAnswerScenario(config, randomInteger):
    verdict = validateFinalAnswerConfig(config)
    if verdict is Invalid:
        return invalidResult(verdict.reason)

    globalItemSet = buildGlobalItemSet(config.globalSize)
    drawnItems = pickRandomItems(globalItemSet, config.finalAnswerSetSize, randomInteger)
    finalAnswerSet = createSubset(globalItemSet, FinalAnswerSet, drawnItems)
    partition = partitionItemSet(globalItemSet, [finalAnswerSet])   # never Invalid: config is valid
    match = startFinalAnswerMatch(config.playerCount)

    try:
        match = playFinalAnswerTurn(match, partition, config.clientAnswerFor(copy of finalAnswerSet.items))
    catch InvalidFinalAnswer as error:
        return invalidResult(error.reason)

    while isFinalAnswerMatchOver(match) is false:
        opponentAnswer = pickRandomItems(globalItemSet, config.finalAnswerSetSize, randomInteger)
        match = playFinalAnswerTurn(match, partition, opponentAnswer)

    return ScenarioResult {
        status: Completed,
        partition,
        clientStatus: status of the player at position 1,
        winnerPosition: position of the Winner (always present)
    }
```

### Guessing response flow

```
function validateGuessingResponseConfig(config):
    verdict = validateCommonSettings(config)
    if verdict is Invalid:
        return verdict
    if config.playerSetSize < 1:
        return Invalid "player set must not be empty"
    if config.playerCount * config.playerSetSize > config.globalSize:
        return Invalid "not enough items to deal every player set"
    if config.guessSize < 1:
        return Invalid "guess must not be empty"
    if config.guessSize >= config.globalSize:
        return Invalid "guess must be smaller than the global set"
    return Valid

function dealPlayerSets(globalItemSet, playerCount, playerSetSize, randomInteger):
    pool = copy of globalItemSet
    playerSets = empty list
    for position from 1 to playerCount:
        if playerSetSize is equal to size(pool):
            items = copy of pool             # the last items: nothing left to draw from
        else:
            items = pickRandomItems(pool, playerSetSize, randomInteger)
        append createSubset(globalItemSet, PlayerSet, items, position) to playerSets
        remove items from pool
    return playerSets

function randomOpponentResponse(partition, position, guess, randomInteger):
    options = allowedResponses(matchingItems(partition, position, guess))
    return options[randomInteger(0, size(options) - 1)]

function runGuessingResponseScenario(config, randomInteger):
    verdict = validateGuessingResponseConfig(config)
    if verdict is Invalid:
        return invalidResult(verdict.reason)

    globalItemSet = buildGlobalItemSet(config.globalSize)
    playerSets = dealPlayerSets(globalItemSet, config.playerCount, config.playerSetSize, randomInteger)
    partition = partitionItemSet(globalItemSet, playerSets)         # never Invalid: config is valid
    guess = pickRandomItems(globalItemSet, config.guessSize, randomInteger)
    round = startGuessingResponseRound(config.playerCount, guess)

    while isGuessingResponseRoundOver(round) is false:
        position = currentPlayer(round.turns).position
        if position is equal to 1:
            clientSet = findSubset(partition, PlayerSet, position)
            response = config.clientResponseFor(copy of clientSet.items, copy of guess)
        else:
            response = randomOpponentResponse(partition, position, guess, randomInteger)

        try:
            round = playGuessingResponseTurn(round, partition, response)
        catch InvalidResponse as error:
            return invalidResult(error.reason)

    return ScenarioResult {
        status: Completed,
        partition,
        guess,
        shownBy: round.shownBy,          # none when everyone skipped
        shownItem: round.shownItem
    }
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

function runGuessingResponseScale(globalSizes, playerCounts, playerSetSizes, guessSizes, clientResponseFor, randomInteger):
    report = empty list
    for each globalSize in globalSizes:
        for each playerCount in playerCounts:
            for each playerSetSize in playerSetSizes:
                for each guessSize in guessSizes:
                    config = { flow: GuessingResponse, globalSize, playerCount, playerSetSize, guessSize, clientResponseFor }
                    append runScenario(config, randomInteger) to report
    return report
```

Notes:

- Values not listed in a `ScenarioResult` are `none`.
- `dealPlayerSets` takes the last items directly because `pickRandomItems` never draws a whole set.
- Both loops end: a match ends when its `Winner` exists, and a guessing response round ends at the first `Show` or after position N.
