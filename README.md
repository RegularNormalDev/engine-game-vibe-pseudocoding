# Engine Game Prototype: vibe-pseudocoding

The core of an Engine Game, designed as **language-agnostic pseudocode** by working with an AI agent.

This repository is the companion to a series on the YouTube channel [Regular Normal Dev](https://www.youtube.com/channel/UCb_C3YQt7vnKG807gzktKvA). In the series we build an Engine Game and reason about how to develop it.

**Coding is the less important part. Reasoning and taking decisions is the most important**, and that is what the series tries to explain.

## Delivery 4

Delivery 4 starts from the output of delivery 3, where a client can play a whole match against random opponents. It works on two things: a real turn mechanism, instead of the simplest one that made delivery 3 playable, and `GameSession`, the most basic version of what holds the state of a game: it starts one from the game settings, receives the moves of the players, and shows each player only their own view. A client builds any game from the same settings, like Lego blocks: a whole match, one against bots, or a short tutorial of one action. The rules become pure functions, also the ones that make a random choice, and only `GameSession` holds state ("functional core, imperative shell").

Each step is summarized in the [delivery README](deliverable4/README.md), and the current decisions are in [intent.md](deliverable4/interaction5/intent.md).

| Module | What it does |
|---|---|
| `game`: [`game-session`](deliverable4/interaction5/game/game-session-pseudocode.md) | The door of the Engine, and the only part with state. Starts a game, applies the moves of the players and the time limits, and gives each player only their own view. |
| `game`: [`game-settings`](deliverable4/interaction5/game/game-settings-pseudocode.md) | What a client chooses before a game starts, like Lego blocks: the players, the bots, the sizes, the actions, and when the game ends. |
| [`bot`](deliverable4/interaction5/bot/bot-pseudocode.md) | Picks a random move for a bot, a player that the Engine plays. |
| `action`: [`action`](deliverable4/interaction5/action/action-pseudocode.md) | Defines what every action has in common: who must act, who submits the move, whether there is a choice, and what is required next. |
| `action`: [`guess`](deliverable4/interaction5/action/guess-pseudocode.md) | Checks a player's guess, requires the other players to respond, and decides who knows what about its outcome. |
| `action`: [`guessing-response`](deliverable4/interaction5/action/guessing-response-pseudocode.md) | Decides how a player may respond to a guess: show one matching item or skip. |
| `action`: [`final-answer`](deliverable4/interaction5/action/final-answer-pseudocode.md) | Judges a player's single final answer, and says who wins or is eliminated. The core rule of the game. |
| `item`: [`item-collection`](deliverable4/interaction5/item/item-collection-pseudocode.md) | Defines the Global Item Set, its subsets and the Remaining Item Set, and keeps subsets from overlapping. |
| `item`: [`item-distribution`](deliverable4/interaction5/item/item-distribution-pseudocode.md) | Draws the Final Answer Set and gives each player a Player Set. A game has from 2 to 8 players. |
| [`randomness`](deliverable4/interaction5/randomness/randomness-pseudocode.md) | Makes every random choice: picks distinct items, puts a list in random order, and picks one of a list. A game starts from a seed, so it can be repeated exactly. |
| [`match`](deliverable4/interaction5/match/match-pseudocode.md) | Holds the players and the finished turns, says when there is a winner, and gives each player only what they may know. |
| `turn`: [`turn`](deliverable4/interaction5/turn/turn-pseudocode.md) | Defines what every turn has in common: who must act now, what happens with a move, when the turn is over, and what comes next. |
| `turn`: [`main-turn`](deliverable4/interaction5/turn/main-turn-pseudocode.md) | Plays one main action of any kind: checks its move, waits for its sub turn if it has one, and applies its outcome to the match. |
| `turn`: [`sequential-main-turn`](deliverable4/interaction5/turn/sequential-main-turn-pseudocode.md) | Defines `SequentialMainTurn`, "I go, you go": one player must act, and then the next one. |
| `turn`: [`sub-turn`](deliverable4/interaction5/turn/sub-turn-pseudocode.md) | Runs any chained action, one player at a time. Today, the responses to one guess. |
| [`scale-run`](deliverable4/interaction5/scale-run/scale-run-pseudocode.md) | Only for testing. Plays the same game with many sizes, and reports how each one went. It holds no game rules. |

To check the test cases of this delivery, see the [test case review](https://claude.ai/artifact/Y7gSQDTuz5ZDyD4noYnh9T).

To see which functions are pure and where the state is, now and at the start of this delivery, see the [engine purity map](https://claude.ai/artifact/CHFFe3GpRSnx7yfHDdyga9#layers).

The full step-by-step reasoning of the earlier deliveries is in the [`delivery1` branch](https://github.com/RegularNormalDev/engine-game-vibe-pseudocoding/tree/delivery1), the [`delivery2` branch](https://github.com/RegularNormalDev/engine-game-vibe-pseudocoding/tree/delivery2) and the [`delivery3` branch](https://github.com/RegularNormalDev/engine-game-vibe-pseudocoding/tree/delivery3). To check their test cases, see the test case reviews of [delivery 2](https://claude.ai/artifact/JRxG2WuYJehRM1qNEddtZM) and [delivery 3](https://claude.ai/artifact/Nfrc1HYx596RknoB7Pnsof).

The shared terms and naming rules are in [vocabulary.md](vocabulary.md).

A delivery is published on the `develop` branch, where the implementation follows it, and reaches `main` when a client plays it. The rules the AI agent works under, the git flow included, are in [CLAUDE.md](CLAUDE.md).
