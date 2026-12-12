# Game Core: Pseudocode Specification

## Summary

This project designs the core rules of a turn-based game as **language-agnostic pseudocode**. It makes no technology choices. The pseudocode is the specification: any developer or AI agent can later implement it in JavaScript, TypeScript, Python, Java, C#, Rust, Go, or any other language.

The work follows Clean Code, Test-Driven Development, Domain-Driven Design, and Extreme Programming. Every behavior is written as given / when / then test cases before its pseudocode.

## How the project is organized

```
deliverable1/
    interaction1/   first rules (final-answer)
    interaction2/   randomness added
    interaction3/   turn-flow added, final-answer extended with win and lose rules
    interaction4/   config added, final-answer edge cases tightened
    interaction5/   bug fixes: no match ends with zero winners or with two winners (output of deliverable1)
```

- Each **deliverable** is a root folder. Each **interaction** is one step inside it.
- Each interaction contains a copy of every module file from the previous interaction, plus the modules it changed, and an `intent.md` that records the goal, priorities, module changes, and decisions.
- Modules are folders named after domain concepts. Interactions are snapshots: earlier files are never deleted.

**The implementation must follow the interactions and the logic of this engine.** Implement each module from its pseudocode, check it against its test cases, and read the matching `intent.md` to understand why a rule exists before changing it.

## Deliverable 1: output

The output of deliverable1 is **interaction5**. It contains four modules. Every match ends with **exactly one winner**: never zero, never two.

### `final-answer` (the most important module)

`final-answer` decides whether a player's single final answer matches the correct collection of items. It is the core rule of the game.

- The correct collection has one or N items, is never empty, and has no duplicates.
- The answer is given once, and it is judged once.
- A **correct** answer has the same size as the collection, has no duplicates, and contains every correct item. Order does not matter.
- A same-size answer that misses a correct item is **incorrect**.
- An answer that is **empty**, contains a **duplicate**, or has a **different size** is not a valid input. It raises `InvalidFinalAnswer`. It is an error, not a game result, so it changes no state and eliminates no one.
- The module also gives the outcome of an answer (`Won` or `Lost`) and the automatic win for the last remaining player (`resolveLastRemaining`). The automatic win applies only after an elimination, never after a correct answer, and the remaining count is never 0.

### `randomness`

Picks one or more distinct items at random from the global set, so that a round's correct collection is a small portion of it. The count must be at least 1 and smaller than the size of the global set, which must have at least 2 items. The random source is passed in, so runs can be reproduced.

### `turn-flow`

Manages turns for a match of at least 2 players. Each player is `{ position, status }`, with status `Active`, `Eliminated`, or `Winner`. Turns go from position 1 to N with no wrap-around. A correct answer makes the player the only `Winner` and ends the match at once. A wrong answer eliminates the player. When one active player remains, that player wins without answering. An invalid answer changes nothing. A cyclic main turn is planned for a later delivery.

### `config`

A module created for this delivery to scale the inputs of the engine: the size of the global set, the size of the subset used for the final answer, and the number of players. It builds a scenario from these inputs, runs it through the other modules, and reports the outcome, keeping invalid configs and answers visible with their reasons. It holds no game rules of its own, and it exists for this delivery's purpose, so it may be removed or replaced in a later delivery.

## Working on this project

- Start each interaction by reading the previous `intent.md` and the relevant module files.
- Change the pseudocode first, then update `intent.md`.
- Keep the structure flat: no helper folders inside an interaction.
- Do not add source code or build files until the implementation phase is requested.
