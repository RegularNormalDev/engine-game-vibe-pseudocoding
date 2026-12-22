# Engine Game Prototype: vibe-pseudocoding

The core of an Engine Game, designed as **language-agnostic pseudocode** by working with an AI agent.

This repository is the companion to a series on the YouTube channel [Regular Normal Dev](https://www.youtube.com/channel/UCb_C3YQt7vnKG807gzktKvA). In the series we build an Engine Game and reason about how to develop it.

**Coding is the less important part. Reasoning and taking decisions is the most important**, and that is what the series tries to explain.

## Delivery 3

This branch is where delivery 3 is developed. It starts from the six modules of delivery 2. It adds `action` and `guess`. Two modules now have more than one file: `turn` has `turn-flow` and `sub-turn`, and `config` has `isolated-config`, `connected-config` and `item-distribution`. A client can now play a whole match against random opponents: on each turn a guess or a Final Answer, until there is one winner.

Each step is summarized in the [delivery README](deliverable3/README.md), and the current decisions are in [intent.md](deliverable3/interaction4/intent.md).

| Module | What it does |
|---|---|
| [`action`](deliverable3/interaction4/action/action-pseudocode.md) | Defines what every action has in common: who must act, who submits the move, whether there is a choice, and what is required next. |
| [`guess`](deliverable3/interaction4/guess/guess-pseudocode.md) | Checks a player's guess, requires the other players to respond, and decides who knows what about its outcome. |
| [`guessing-response`](deliverable3/interaction4/guessing-response/guessing-response-pseudocode.md) | Decides how a player may respond to a guess: show one matching item or skip. |
| [`item-collection`](deliverable3/interaction4/item-collection/item-collection-pseudocode.md) | Defines the Global Item Set, its subsets and the Remaining Item Set, and keeps subsets from overlapping. |
| [`final-answer`](deliverable3/interaction4/final-answer/final-answer-pseudocode.md) | Judges a player's single final answer and gives the win or lose outcome. The core rule of the game. |
| [`randomness`](deliverable3/interaction4/randomness/randomness-pseudocode.md) | Picks distinct items at random from the Global Item Set. |
| `turn`: [`turn-flow`](deliverable3/interaction4/turn/turn-flow-pseudocode.md) | Runs the main turns of a match, each with a guess or a Final Answer, until there is one winner. Gives each player only what they may know. |
| `turn`: [`sub-turn`](deliverable3/interaction4/turn/sub-turn-pseudocode.md) | Runs the responses to one guess, starting with the player after the guesser. |
| `config`: [`isolated-config`](deliverable3/interaction4/config/isolated-config-pseudocode.md) | Only for testing. Runs the final-answer, the guessing-response or the guess flow on its own, at different scales. It holds no game rules. |
| `config`: [`connected-config`](deliverable3/interaction4/config/connected-config-pseudocode.md) | Only for testing. Runs whole matches between a client and random opponents, at different scales. It holds no game rules. |
| `config`: [`item-distribution`](deliverable3/interaction4/config/item-distribution-pseudocode.md) | Draws the Final Answer Set and gives each player a Player Set. |

To check the test cases of this delivery, see the [test case review](https://claude.ai/artifact/Nfrc1HYx596RknoB7Pnsof).

The full step-by-step reasoning of the earlier deliveries is in the [`delivery1` branch](https://github.com/RegularNormalDev/engine-game-vibe-pseudocoding/tree/delivery1) and the [`delivery2` branch](https://github.com/RegularNormalDev/engine-game-vibe-pseudocoding/tree/delivery2). To check the test cases of delivery 2, see its [test case review](https://claude.ai/artifact/JRxG2WuYJehRM1qNEddtZM).

The shared terms and naming rules are in [vocabulary.md](vocabulary.md).

The rules the AI agent works under are in [CLAUDE.md](CLAUDE.md).
