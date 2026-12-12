# Engine Game Prototype: vibe-pseudocoding

The core of an Engine Game, designed as **language-agnostic pseudocode** by working with an AI agent.

This repository is the companion to a series on the YouTube channel [Regular Normal Dev](https://www.youtube.com/channel/UCb_C3YQt7vnKG807gzktKvA). In the series we build an Engine Game and reason about how to develop it.

**Coding is the less important part. Reasoning and taking decisions is the most important**, and that is what the series tries to explain.

## What "vibe-pseudocoding" means here

Vibe-pseudocoding is directing an AI agent in conversation, with pseudocode as the result instead of source code.

- **No technology choices.** No language, framework or infrastructure. Anyone can implement the pseudocode later in the language they prefer.
- **Tests first.** Each behavior is described as given / when / then cases before its pseudocode.
- **Decisions are written down.** Each step has an `intent.md` with its goal, priorities, changes and decisions, including what was left out.
- **Small steps.** Each step is a complete snapshot, so you can compare two of them and see what changed.

The rules the agent works under are in [CLAUDE.md](CLAUDE.md). They draw on Clean Code, Test-Driven Development, Domain-Driven Design and Extreme Programming.

## How the reasoning evolved

Follow the four steps in order. This is the heart of the repository.

| Step | Question | What was decided |
|---|---|---|
| [Interaction 1](deliverable1/interaction1/intent.md) | What is the most critical rule? | Judging the final answer. It must match the correct collection exactly: same size, no duplicates, order ignored, one attempt. |
| [Interaction 2](deliverable1/interaction2/intent.md) | Where does the correct collection come from? | A random pick of distinct items. The random source is passed in, so tests can be repeated. |
| [Interaction 3](deliverable1/interaction3/intent.md) | How do several players play? | Turns in order, a wrong answer eliminates, the last active player wins. `final-answer` decides the outcome and `turn-flow` only applies it. |
| [Interaction 4](deliverable1/interaction4/intent.md) | How do we try average and edge cases? | A `config` module that scales items and players. Earlier rules were also revised. |

Decisions are allowed to change. Two examples from interaction 4:

- An empty, duplicated or wrong-size answer was `Incorrect` in interaction 1. It became an **error** that changes no state and eliminates no one.
- Interaction 2 allowed picking the whole global set. Now the correct collection must be **smaller** than the global set.

## The engine so far

The output of the first delivery is [interaction 4](deliverable1/interaction4/), with four modules.

| Module | What it does |
|---|---|
| [`final-answer`](deliverable1/interaction4/final-answer/final-answer-pseudocode.md) | Judges a player's single final answer and gives the win or lose outcome. The core rule of the game. |
| [`randomness`](deliverable1/interaction4/randomness/randomness-pseudocode.md) | Picks distinct items at random from the global set. |
| [`turn-flow`](deliverable1/interaction4/turn-flow/turn-flow-pseudocode.md) | Manages turn order, elimination and the end of the match. |
| [`config`](deliverable1/interaction4/config/config-pseudocode.md) | Builds and runs scenarios with different set sizes and player counts. It holds no game rules. |

## How to use this repository

1. Watch the series on the [channel](https://www.youtube.com/channel/UCb_C3YQt7vnKG807gzktKvA).
2. Read the [summary of deliverable 1](deliverable1/README.md).
3. Read each `intent.md` in order to understand why a rule exists.
4. To implement it, take the modules of interaction 4, write them in any language, and check them against their test cases.

```
deliverableN/
    interactionN/
        moduleX/
            moduleX-pseudocode.md
        intent.md
```

## Status

Deliverable 1 is complete. It is a prototype: things such as a cyclic main turn, scoring and player names are deliberately left for later.
