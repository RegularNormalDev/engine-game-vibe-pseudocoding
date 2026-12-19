# Delivery 2

Delivery 2 starts from the output of delivery 1 and builds the response to a guess.

The guessing action itself is not built in this delivery: `config` generates the guess, only to test and play with the new `guessing-response` module. Guessing will be built in another delivery.

| Interaction | What it did |
|---|---|
| [1](interaction1/intent.md) | Added `item-collection` (global set, its subsets and the remaining set) and connected the other modules to it. |
| [2](interaction2/intent.md) | Added the core of `guessing-response`. |
| [3](interaction3/intent.md) | Added a guessing response round to `turn-flow`, to play `guessing-response` in turns. |
| [4](interaction4/intent.md) | Let `config` run either flow on its own, at different scales. |
| [5](interaction5/intent.md) | Gave confusing names clearer ones. No rule changed. |

Interaction 5 is the current output. To check its test cases, see the [test case review](https://claude.ai/artifact/JRxG2WuYJehRM1qNEddtZM).

| Module | What it does |
|---|---|
| [`guessing-response`](interaction5/guessing-response/guessing-response-pseudocode.md) | Decides how a player may respond to a guess. Playable in turns and scenarios. |
| [`item-collection`](interaction5/item-collection/item-collection-pseudocode.md) | Defines the sets of items and keeps subsets from overlapping. |
| [`final-answer`](interaction5/final-answer/final-answer-pseudocode.md) | Judges a player's single final answer and gives the win or lose outcome. |
| [`randomness`](interaction5/randomness/randomness-pseudocode.md) | Picks distinct items at random from the global set. |
| [`turn-flow`](interaction5/turn-flow/turn-flow-pseudocode.md) | Manages turn order for the final-answer match and the guessing response round. |
| [`config`](interaction5/config/config-pseudocode.md) | Runs one flow per scenario, at different scales. It holds no game rules. |

The terms used here are defined in [vocabulary.md](../vocabulary.md).
