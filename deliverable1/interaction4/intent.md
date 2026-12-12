# Interaction 4: intent

## 1. Goal

First delivery. Build a `config` module that scales the global set, the final-answer subset, and the number of players, so any client or automated tool can run `final-answer` scenarios from average cases to edge cases. Pseudocode only, as CLAUDE.md requires.

## 2. Priorities

1. Edge cases are visible in the output. Invalid configs and invalid answers are reported with reasons, not dropped.
2. Scale is controlled by the caller: global set size, subset size, and player count.
3. Runs are reproducible when a fixed random source is given.
4. Test cases are written before the pseudocode (TDD).

## 3. Modules

| Module | Change | Summary |
|---|---|---|
| `final-answer` | Modified | Empty, duplicate, or wrong-size answers raise `InvalidFinalAnswer` (error, not a result). Tests T3, T4, T6 to T8, and T11 changed to Invalid. Added W6. |
| `randomness` | Modified | Requires at least 2 items and `count < size`. Tests T2, T6, T9 changed to Invalid. Added T10. |
| `turn-flow` | Modified | An invalid answer raises `InvalidFinalAnswer` before any status changes. Added F12. |
| `config` | Created | Replaces the earlier `final-answer-scenarios` folder. `ScenarioConfig`, `validateConfig`, `runScenario`, `runScale`. Scenarios S1 to S3, E1 to E11, R1 to R2. |

## 4. Decisions

- **D1. Module name.** `config`. A module for this delivery's purpose. It holds no game rules and may be removed or replaced in a later delivery.
- **D2. Subset strictly smaller than the global set.** The global set has at least 2 items and the subset has `1 <= subsetSize < globalSize`. Enforced in `randomness` and in `config`.
- **D3. Empty, duplicate, or wrong-size answers are errors.** Such an answer is not expected input. It raises `InvalidFinalAnswer`, changes no state, and eliminates no one. Only a same-size answer with a missing correct item is `Incorrect`.
- **D4. Client is position 1.** The client's answer comes from `clientAnswerFor(correctCollection)`. Opponents at positions 2 to N use `pickRandomItems`.
- **D5. Scale inputs.** The caller controls `globalSize`, `subsetSize`, and `playerCount`. `runScale` takes lists of each and runs every combination.
- **D6. Invalid is reported.** Invalid configs and invalid answers return a result with a reason.
- **D7. Reproducible.** The random source is injected, so the same inputs produce the same report.
- **D8. Deliberately left out:** a UI, output formatting, and any programming language, which stays pseudocode for now.
