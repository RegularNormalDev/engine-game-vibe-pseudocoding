# Engine Game Prototype: vibe-pseudocoding

The core of an Engine Game, designed as **language-agnostic pseudocode** by working with an AI agent.

This repository is the companion to a series on the YouTube channel [Regular Normal Dev](https://www.youtube.com/channel/UCb_C3YQt7vnKG807gzktKvA). In the series we build an Engine Game and reason about how to develop it.

**Coding is the less important part. Reasoning and taking decisions is the most important**, and that is what the series tries to explain.

## Delivery 2

This branch is where delivery 2 is developed. It starts from the result of delivery 1, its four modules, and adds `item-collection` and `guessing-response`. The decisions are in [intent.md](deliverable2/interaction5/intent.md).

| Module | What it does |
|---|---|
| [`guessing-response`](deliverable2/interaction5/guessing-response/guessing-response-pseudocode.md) | Decides how a player may respond to a guess: show one matching item or skip. |
| [`item-collection`](deliverable2/interaction5/item-collection/item-collection-pseudocode.md) | Defines the global set of items, its subsets and the remaining set, and keeps subsets from overlapping. |
| [`final-answer`](deliverable2/interaction5/final-answer/final-answer-pseudocode.md) | Judges a player's single final answer and gives the win or lose outcome. The core rule of the game. |
| [`randomness`](deliverable2/interaction5/randomness/randomness-pseudocode.md) | Picks distinct items at random from the global set. |
| [`turn-flow`](deliverable2/interaction5/turn-flow/turn-flow-pseudocode.md) | Manages turn order for the final-answer match and the guessing response round. |
| [`config`](deliverable2/interaction5/config/config-pseudocode.md) | Runs the final-answer or the guessing-response flow at different scales. It holds no game rules. |

To check the test cases of this delivery, see the [test case review](https://claude.ai/artifact/JRxG2WuYJehRM1qNEddtZM).

The full step-by-step reasoning of delivery 1 is in the [`delivery1` branch](https://github.com/RegularNormalDev/engine-game-vibe-pseudocoding/tree/delivery1).

The shared terms and naming rules are in [vocabulary.md](vocabulary.md).

The rules the AI agent works under are in [CLAUDE.md](CLAUDE.md).
