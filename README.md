# Mystery Game Prototype: vibe-pseudocoding

The core of an Engine Game, designed as **language-agnostic pseudocode** by working with an AI agent.

This repository is the companion to a series on the YouTube channel [Regular Normal Dev](https://www.youtube.com/channel/UCb_C3YQt7vnKG807gzktKvA). In the series we build an Engine Game and reason about how to develop it.

**Coding is the less important part. Reasoning and taking decisions is the most important**, and that is what the series tries to explain.

## Delivery 5

Delivery 5 starts from the output of delivery 4, where a client builds any game from the same settings, like Lego blocks, and only `GameSession` holds state ("functional core, imperative shell"). It prepares the Engine for players on different machines, in four steps: random choices that nobody can work out, pausing and saving a game, players who go away, and a log to replay a game. All four are done. A game starts from a secret seed of 256 bits, and a secure generator makes every random choice from it, the same in every language. It can also be paused, or saved as plain data, and later it goes on exactly where it was. When a player goes away, their turns pass or a bot plays for them, until they come back. When the game is over, it can be played again step by step from its log.

Each step is summarized in the [delivery README](deliverable5/README.md), and the current decisions are in [intent.md](deliverable5/interaction4/intent.md).

| Module | What it does |
|---|---|
| `game`: [`game-session`](deliverable5/interaction4/game/game-session-pseudocode.md) | The door of the Engine, and the only part with state. Starts a game, applies the moves of the players and the time limits, plays for the bots and for players who are away, pauses it, saves it and brings it back, writes its replay log, and gives each player only their own view. |
| `game`: [`game-settings`](deliverable5/interaction4/game/game-settings-pseudocode.md) | What a client chooses before a game starts, like Lego blocks: the players, the bots, the sizes, the actions, and when the game ends. |
| `game`: [`snapshot`](deliverable5/interaction4/game/snapshot-pseudocode.md) | Turns a game into plain data that a client can write down, and checks and reads it when the game comes back. |
| `replay`: [`replay-log`](deliverable5/interaction4/replay/replay-log-pseudocode.md) | Holds what is needed to play a game again: its seed, its settings, when it started, and what happened, in order. It is secret until the game is over. |
| `replay`: [`replay`](deliverable5/interaction4/replay/replay-pseudocode.md) | Plays a game again from its log, up to any event, so a client can show it step by step. |
| [`bot`](deliverable5/interaction4/bot/bot-pseudocode.md) | Picks a random move for a bot, a player that the Engine plays. A bot can also take the place of a player who went away. |
| `action`: [`action`](deliverable5/interaction4/action/action-pseudocode.md) | Defines what every action has in common: who must act, who submits the move, whether there is a choice, and what is required next. |
| `action`: [`guess`](deliverable5/interaction4/action/guess-pseudocode.md) | Checks a player's guess, requires the other players to respond, and decides who knows what about its outcome. |
| `action`: [`guessing-response`](deliverable5/interaction4/action/guessing-response-pseudocode.md) | Decides how a player may respond to a guess: show one matching item or skip. |
| `action`: [`final-answer`](deliverable5/interaction4/action/final-answer-pseudocode.md) | Judges a player's single final answer, and says who wins or is eliminated. The core rule of the game. |
| `item`: [`item-collection`](deliverable5/interaction4/item/item-collection-pseudocode.md) | Defines the Global Item Set, its subsets and the Remaining Item Set, and keeps subsets from overlapping. |
| `item`: [`item-distribution`](deliverable5/interaction4/item/item-distribution-pseudocode.md) | Draws the Final Answer Set and gives each player a Player Set. A game has from 2 to 8 players. |
| [`randomness`](deliverable5/interaction4/randomness/randomness-pseudocode.md) | Makes every random choice: picks distinct items, puts a list in random order, and picks one of a list. A game starts from a secret seed, so it can be repeated exactly, and nobody can work out that seed from what they see. |
| [`match`](deliverable5/interaction4/match/match-pseudocode.md) | Holds the players and the finished turns, says when there is a winner, and gives each player only what they may know. |
| `turn`: [`turn`](deliverable5/interaction4/turn/turn-pseudocode.md) | Defines what every turn has in common: who must act now, what happens with a move, when the turn is over, and what comes next. |
| `turn`: [`main-turn`](deliverable5/interaction4/turn/main-turn-pseudocode.md) | Plays one main action of any kind: checks its move, waits for its sub turn if it has one, and applies its outcome to the match. |
| `turn`: [`sequential-main-turn`](deliverable5/interaction4/turn/sequential-main-turn-pseudocode.md) | Defines `SequentialMainTurn`, "I go, you go": one player must act, and then the next one. |
| `turn`: [`sub-turn`](deliverable5/interaction4/turn/sub-turn-pseudocode.md) | Runs any chained action, one player at a time. Today, the responses to one guess. |
| [`scale-run`](deliverable5/interaction4/scale-run/scale-run-pseudocode.md) | Only for testing. Plays the same game with many sizes, and reports how each one went. It holds no game rules. |

To check the test cases of this delivery, see the [test case review](https://claude.ai/artifact/UDdg6pVWXq9DDCjybBWFKi).

To see which functions are pure and where the state is, now and at the start of this delivery, see the [engine purity map](https://claude.ai/artifact/CHFFe3GpRSnx7yfHDdyga9#layers).

The full step-by-step reasoning of the earlier deliveries is in the [`delivery1` branch](https://github.com/RegularNormalDev/mystery-game-prototype/tree/delivery1), the [`delivery2` branch](https://github.com/RegularNormalDev/mystery-game-prototype/tree/delivery2), the [`delivery3` branch](https://github.com/RegularNormalDev/mystery-game-prototype/tree/delivery3) and the [`delivery4` branch](https://github.com/RegularNormalDev/mystery-game-prototype/tree/delivery4). To check their test cases, see the test case reviews of [delivery 2](https://claude.ai/artifact/JRxG2WuYJehRM1qNEddtZM), [delivery 3](https://claude.ai/artifact/Nfrc1HYx596RknoB7Pnsof) and [delivery 4](https://claude.ai/artifact/Y7gSQDTuz5ZDyD4noYnh9T).

The shared terms and naming rules are in [vocabulary.md](vocabulary.md).

A delivery is published on the `develop` branch, where the implementation follows it, and reaches `main` when a client plays it. The rules the AI agent works under, the git flow included, are in [CLAUDE.md](CLAUDE.md).
