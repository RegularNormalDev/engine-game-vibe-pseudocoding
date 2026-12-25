# Engine Game Prototype: vibe-pseudocoding

The core of an Engine Game, designed as **language-agnostic pseudocode** by working with an AI agent.

This repository is the companion to a series on the YouTube channel [Regular Normal Dev](https://www.youtube.com/channel/UCb_C3YQt7vnKG807gzktKvA). In the series we build an Engine Game and reason about how to develop it.

**Coding is the less important part. Reasoning and taking decisions is the most important**, and that is what the series tries to explain.

## Delivery 4

This branch is where delivery 4 is developed. It starts from the output of delivery 3, where a client can play a whole match against random opponents. It works on two things: a real turn mechanism, instead of the simplest one that made delivery 3 playable, and the most basic Engine Wrapper, which starts a match from the game settings and holds its state. The rules become pure functions, and only the wrapper holds state ("functional core, imperative shell").

Each step is summarized in the [delivery README](deliverable4/README.md), and the current decisions are in [intent.md](deliverable4/interaction2/intent.md).

| Module | What it does |
|---|---|
| [`action`](deliverable4/interaction2/action/action-pseudocode.md) | Defines what every action has in common: who must act, who submits the move, whether there is a choice, and what is required next. |
| [`guess`](deliverable4/interaction2/guess/guess-pseudocode.md) | Checks a player's guess, requires the other players to respond, and decides who knows what about its outcome. |
| [`guessing-response`](deliverable4/interaction2/guessing-response/guessing-response-pseudocode.md) | Decides how a player may respond to a guess: show one matching item or skip. |
| [`item-collection`](deliverable4/interaction2/item-collection/item-collection-pseudocode.md) | Defines the Global Item Set, its subsets and the Remaining Item Set, and keeps subsets from overlapping. |
| [`final-answer`](deliverable4/interaction2/final-answer/final-answer-pseudocode.md) | Judges a player's single final answer, and says who wins or is eliminated. The core rule of the game. |
| [`randomness`](deliverable4/interaction2/randomness/randomness-pseudocode.md) | Picks distinct items at random from the Global Item Set, and puts a list in random order. |
| [`match`](deliverable4/interaction2/match/match-pseudocode.md) | Holds the players and the finished turns, says when there is a winner, and gives each player only what they may know. |
| `turn`: [`turn`](deliverable4/interaction2/turn/turn-pseudocode.md) | Defines what every turn has in common: who must act now, what happens with a move, when the turn is over, and what comes next. |
| `turn`: [`main-turn`](deliverable4/interaction2/turn/main-turn-pseudocode.md) | Plays one main action of any kind: checks its move, waits for its sub turn if it has one, and applies its outcome to the match. |
| `turn`: [`sequential-main-turn`](deliverable4/interaction2/turn/sequential-main-turn-pseudocode.md) | Defines `SequentialMainTurn`, "I go, you go": one player must act, and then the next one. |
| `turn`: [`sub-turn`](deliverable4/interaction2/turn/sub-turn-pseudocode.md) | Runs any chained action, one player at a time. Today, the responses to one guess. |
| `config`: [`isolated-config`](deliverable4/interaction2/config/isolated-config-pseudocode.md) | Only for testing. Runs the final-answer, the guessing-response or the guess flow on its own, at different scales. It holds no game rules. |
| `config`: [`connected-config`](deliverable4/interaction2/config/connected-config-pseudocode.md) | Only for testing. Runs whole matches between a client and random opponents, at different scales. It holds no game rules. |
| `config`: [`item-distribution`](deliverable4/interaction2/config/item-distribution-pseudocode.md) | Draws the Final Answer Set and gives each player a Player Set. |

To see which functions are pure and where the state is at the start of this delivery, see the [engine purity map](https://claude.ai/artifact/CHFFe3GpRSnx7yfHDdyga9#layers).

The full step-by-step reasoning of the earlier deliveries is in the [`delivery1` branch](https://github.com/RegularNormalDev/engine-game-vibe-pseudocoding/tree/delivery1), the [`delivery2` branch](https://github.com/RegularNormalDev/engine-game-vibe-pseudocoding/tree/delivery2) and the [`delivery3` branch](https://github.com/RegularNormalDev/engine-game-vibe-pseudocoding/tree/delivery3). To check their test cases, see the test case reviews of [delivery 2](https://claude.ai/artifact/JRxG2WuYJehRM1qNEddtZM) and [delivery 3](https://claude.ai/artifact/Nfrc1HYx596RknoB7Pnsof).

The shared terms and naming rules are in [vocabulary.md](vocabulary.md).

The rules the AI agent works under are in [CLAUDE.md](CLAUDE.md).
