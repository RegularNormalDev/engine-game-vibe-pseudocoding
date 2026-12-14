# Config: pseudocode

## 1. Responsibility

Build scenarios from inputs that scale the global set, the Final Answer Set, and the number of players, run them through the other modules, and report the outcome of each scenario.

## 2. Domain rules

- A `ScenarioConfig` has:
  - `globalSize`: the number of items in the global set.
  - `subsetSize`: the number of items in the Final Answer Set drawn from the global set.
  - `playerCount`: the number of players.
  - `clientAnswerFor`: a function that receives the drawn Final Answer Set and returns the client's final answer (position 1).
- The global set is `[1, 2, ..., globalSize]`, built with plain numbers.
- A config is **valid** only if all of these hold:
  - `globalSize >= 2` (the global set has at least 2 items, see `randomness`).
  - `1 <= subsetSize < globalSize` (the subset is never empty and never the whole global set, see `randomness`).
  - `playerCount >= 2` (see `turn-flow`).
- An invalid config returns `Invalid` with a reason. It is never silently fixed.
- The client's final answer may raise `InvalidFinalAnswer` (see `final-answer`). The scenario then returns `Invalid` with that reason, and no match outcome is reported.
- The Final Answer Set is drawn with `pickRandomItems`, made the Final Answer Set with `createSubset`, and the global set is split with `partitionItemSet`. All other items are the `RemainingItemSet`.
- No `Player` subsets are dealt yet.
- Opponents at positions 2 to N answer with `pickRandomItems` using the same `subsetSize`.
- Passing a fixed `randomInteger` makes a scenario reproducible.
- This module reads outcomes only. It does not change the rules of any module.

## 3. Test cases

Written before the behavior. Each case is given / when / then. Cases are split into kinds, tested differently:

- **Game results (T):** the scenario completes and reports the match outcome.
- **Invalid input (I):** the scenario returns `Invalid` with a reason, for an invalid config or an `InvalidFinalAnswer` from the client. No match outcome is reported.
- **Precondition failures:** none. `validateConfig` rejects every invalid config before any module is called, so no `assert` can fail through `config`.
- **Scale runs (R):** many scenarios at once.

### 3.1 Game results

| # | Given | When | Then |
|---|---|---|---|
| T1 | `globalSize 10`, `subsetSize 3`, `playerCount 4`, `clientAnswerFor` returns the Final Answer Set | `runScenario` | Client is the only `Winner`; the match is over |
| T2 | `globalSize 10`, `subsetSize 3`, `playerCount 4`, `clientAnswerFor` returns 3 global items that miss one correct item | `runScenario` | Client is `Eliminated`; the match continues with position 2 |
| T3 | `globalSize 5`, `subsetSize 2`, `playerCount 3`, `clientAnswerFor` returns a 2-item answer that misses one correct item, opponent picks come from `randomness` | `runScenario` | Client is `Eliminated`; the match ends with exactly one `Winner` (chosen by the opponents) |
| T4 | `globalSize 5`, `subsetSize 4`, `playerCount 2`, `clientAnswerFor` returns the Final Answer Set | `runScenario` | Client is `Winner` (largest allowed subset); position 2 stays `Active`; exactly one `Winner` |

### 3.2 Invalid input

| # | Given | When | Then |
|---|---|---|---|
| I1 | `globalSize 0` | `runScenario` | `Invalid`: the global set must have at least 2 items |
| I2 | `globalSize 1`, `subsetSize 1` | `runScenario` | `Invalid`: the global set must have at least 2 items |
| I3 | `globalSize 5`, `subsetSize 0` | `runScenario` | `Invalid`: the final answer set must not be empty |
| I4 | `globalSize 5`, `subsetSize 6` | `runScenario` | `Invalid`: the subset must be smaller than the global set |
| I5 | `globalSize 5`, `subsetSize 5` | `runScenario` | `Invalid`: the subset must be smaller than the global set |
| I6 | `globalSize 5`, `subsetSize 2`, `playerCount 1` | `runScenario` | `Invalid`: at least 2 players are needed |
| I7 | `globalSize 5`, `subsetSize 2`, `playerCount 0` | `runScenario` | `Invalid`: at least 2 players are needed |
| I8 | `globalSize 5`, `subsetSize 2`, `playerCount 2`, `clientAnswerFor` returns an empty list | `runScenario` | `Invalid`: reason is the `InvalidFinalAnswer` (empty answer); no match outcome |
| I9 | `globalSize 5`, `subsetSize 2`, `playerCount 2`, `clientAnswerFor` returns a list with a duplicate | `runScenario` | `Invalid`: reason is the `InvalidFinalAnswer` (duplicate item); no match outcome |
| I10 | `globalSize 10`, `subsetSize 3`, `playerCount 4`, `clientAnswerFor` returns 2 items | `runScenario` | `Invalid`: reason is the `InvalidFinalAnswer` (size differs from the Final Answer Set); no match outcome |
| I11 | `globalSize 10`, `subsetSize 3`, `playerCount 4`, `clientAnswerFor` returns 2 correct items and `99` | `runScenario` | `Invalid`: reason is the `InvalidFinalAnswer` (item is not in the global set); no match outcome |

### 3.3 Scale runs

| # | Given | When | Then |
|---|---|---|---|
| R1 | lists of global sizes, subset sizes, and player counts, and a `clientAnswerFor` | `runScale` | One report row per combination; invalid combinations are kept in the report with their reason, not dropped |
| R2 | the same lists, `clientAnswerFor`, and a fixed `randomInteger` | `runScale` twice | Both runs return identical reports (reproducible) |

## 4. Pseudocode

```
record ScenarioConfig = { globalSize, subsetSize, playerCount, clientAnswerFor }
record ScenarioResult = { status, reason, clientStatus, winnerPosition }

function buildGlobalItemSet(globalSize):
    assert globalSize >= 2
    return [1, 2, ..., globalSize]

function validateConfig(config):
    if config.globalSize < 2:
        return Invalid "global set must have at least 2 items"
    if config.subsetSize < 1:
        return Invalid "final answer set must not be empty"
    if config.subsetSize >= config.globalSize:
        return Invalid "subset must be smaller than the global set"
    if config.playerCount < 2:
        return Invalid "at least 2 players are needed"
    return Valid

function runScenario(config, randomInteger):
    verdict = validateConfig(config)
    if verdict is Invalid:
        return ScenarioResult { status: Invalid, reason: verdict.reason }

    globalSet = buildGlobalItemSet(config.globalSize)
    drawnItems = pickRandomItems(globalSet, config.subsetSize, randomInteger)
    finalAnswerSet = createSubset(globalSet, FinalAnswerSet, drawnItems)
    partition = partitionItemSet(globalSet, [finalAnswerSet])   # never Invalid: config is valid
    match = startMatch(config.playerCount)

    # position 1 is the client: the answer comes from clientAnswerFor
    try:
        clientAnswer = config.clientAnswerFor(copy of finalAnswerSet.items)
        match = playTurn(match, partition, clientAnswer)
    catch InvalidFinalAnswer as error:
        return ScenarioResult { status: Invalid, reason: error.reason }

    # positions 2 to N are opponents: answers come from randomness
    while isOver(match) is false:
        opponentAnswer = pickRandomItems(globalSet, config.subsetSize, randomInteger)
        match = playTurn(match, partition, opponentAnswer)

    return ScenarioResult {
        status: Completed,
        reason: none,
        clientStatus: status of the player at position 1,
        winnerPosition: position of the Winner (always present)
    }

function runScale(globalSizes, subsetSizes, playerCounts, clientAnswerFor, randomInteger):
    report = empty list
    for each globalSize in globalSizes:
        for each subsetSize in subsetSizes:
            for each playerCount in playerCounts:
                config = { globalSize, subsetSize, playerCount, clientAnswerFor }
                append runScenario(config, randomInteger) to report
    return report
```

Notes:

- `clientAnswerFor` receives the drawn Final Answer Set, so a scenario can give the client the Final Answer Set (T1, T4), a wrong one (T2, T3), or an invalid one (I8 to I11).
- Invalid configs and invalid answers stay in the report with their reason, so edge cases remain visible.
- The loop in `runScenario` ends because `turn-flow` ends the match when its one Winner exists.
