# Engine Game Prototype: vibe-pseudocoding

The core of an Engine Game, designed as **language-agnostic pseudocode** by working with an AI agent.

This repository is the companion to a series on the YouTube channel [Regular Normal Dev](https://www.youtube.com/channel/UCb_C3YQt7vnKG807gzktKvA). In the series we build an Engine Game and reason about how to develop it.

**Coding is the less important part. Reasoning and taking decisions is the most important**, and that is what the series tries to explain.

## Delivery 2

This branch is where delivery 2 is developed. It starts from the result of delivery 1: its four modules and a [summary of its decisions](deliverable2/interaction1/intent.md).

| Module | What it does |
|---|---|
| [`final-answer`](deliverable2/interaction1/final-answer/final-answer-pseudocode.md) | Judges a player's single final answer and gives the win or lose outcome. The core rule of the game. |
| [`randomness`](deliverable2/interaction1/randomness/randomness-pseudocode.md) | Picks distinct items at random from the global set. |
| [`turn-flow`](deliverable2/interaction1/turn-flow/turn-flow-pseudocode.md) | Manages turn order, elimination and the end of the match. |
| [`config`](deliverable2/interaction1/config/config-pseudocode.md) | Builds and runs scenarios with different set sizes and player counts. It holds no game rules. |

The full step-by-step reasoning of delivery 1 is in the [`delivery1` branch](https://github.com/RegularNormalDev/engine-game-vibe-pseudocoding/tree/delivery1).

The rules the AI agent works under are in [CLAUDE.md](CLAUDE.md).
