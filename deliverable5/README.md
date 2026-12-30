# Delivery 5

Delivery 5 starts from the output of delivery 4. It prepares the Engine for players on different machines, and follows the [final proposal of issue #8](https://github.com/RegularNormalDev/mystery-game-prototype/issues/8#issuecomment-8229866308).

The Engine only gives the rules: it knows nothing about networks, and it has no timer. The app that uses it connects the players, notices when one of them goes away, and decides what to do.

**Where the state is:** in the same place as at the end of delivery 4. The rules are pure functions, and only `GameSession`, around them, holds state. Now it also knows whether the game is paused, the remaining time, who plays each seat, and what happened so far. The [engine purity map](https://claude.ai/artifact/CHFFe3GpRSnx7yfHDdyga9#layers) of delivery 4 shows it, without what is new here.

| Interaction | What it did |
|---|---|
| [1](interaction1/intent.md) | Started from the output of delivery 4 and made the random choices secure. A seed now has 256 bits, and every random number comes from SHA-256, with the seed and a counter. So nobody can work out the seed from what a player sees, even with a program, and the only way to find the hidden sets is to play. The same seed still gives the same game in every language, and there are check vectors to test it. The game plays the same. |
| [2](interaction2/intent.md) | A game can stop and go on later. A client can pause it, and the time goes on from what was left. It can save it as plain data, a snapshot, and bring it back paused, also in another language. For that, each action and turn type has a name now. `tick` applies the time limits for no player, so a client can use its own timer. |
| [3](interaction3/intent.md) | A game goes on when a player goes away. Every position has a seat, and its state is `Present`, `Away` or `Bot`. The client changes it with four calls. The turns of an away player pass at once, a bot can play for them, and they can come back. When everyone is away, the game pauses by itself, and the last one to go away does not lose their turn. Kicking a player needs no call of its own. |
| [4](interaction4/intent.md) | A game can be played again. The session writes a log with the seed, the settings and what happened, and nothing that follows from it, such as the moves of the bots. With the log, a client can show the game step by step, exactly as it was. It is secret until the game is over, because it has the seed, and it has numbers instead of the IDs of the players. The client keeps it next to the snapshot, and a saved game goes on with it. |

Interaction 4 is the output of this delivery.

**How the modules fit together:**

```mermaid
flowchart TD
    client(["Client"])
    ownAction["a main action<br/>that a client adds"]

    subgraph gameFolder["game"]
        session["game-session<br/>the only part with state"]
        settings["game-settings"]
        snapshot["snapshot"]
    end

    subgraph replayFolder["replay"]
        replayLog["replay-log"]
        replay["replay"]
    end

    subgraph turnFolder["turn"]
        turn["turn"]
        sequential["sequential-main-turn"]
        mainTurn["main-turn"]
        subTurn["sub-turn"]
    end

    subgraph actionFolder["action"]
        guess["guess"]
        finalAnswer["final-answer"]
        response["guessing-response"]
    end

    client -->|"chooses the settings"| settings
    client -->|"starts a game, sends moves, asks for views, changes seats, pauses, saves and restores"| session
    client -->|"plays a game again"| replay
    client -.->|"can add"| ownAction
    session -->|"checks the settings"| settings
    session -->|"turns itself into data, and back"| snapshot
    snapshot -->|"checks the settings and the registry"| settings
    session -->|"writes each event"| replayLog
    replay -->|"checks the log"| replayLog
    replay -->|"makes the same calls again"| session
    replayLog -->|"uses the names"| snapshot
    session -->|"submits a move, gets a new match"| turn
    turn -->|"a main action"| sequential
    turn -->|"a response"| mainTurn
    sequential --> mainTurn
    mainTurn -->|"the others must respond"| subTurn
    mainTurn -->|"checks the move, gets the outcome"| guess
    mainTurn --> finalAnswer
    mainTurn --> ownAction
    subTurn -->|"checks the response"| response
    guess -.->|"requires"| response
    settings -.->|"turn type"| sequential
    settings -.->|"main actions"| guess
    settings -.-> finalAnswer
```

A full arrow is a call, and a dotted one is only a choice or a requirement. `turn` and the actions never call `game-session`: they return a new match or an outcome, and only `game-session` keeps the match. The groups are folders. The chart shows the main calls, and leaves out `match`, `bot`, `item`, `randomness` and the file `action`, the blueprint that every action follows.

| Module | What it does |
|---|---|
| `game`: [`game-session`](interaction4/game/game-session-pseudocode.md) | The door of the Engine, and the only part with state. Starts a game, applies the moves of the players and the time limits, plays for the bots and for players who are away, pauses it, saves it and brings it back, writes its replay log, and gives each player only their own view. |
| `game`: [`game-settings`](interaction4/game/game-settings-pseudocode.md) | What a client chooses before a game starts, like Lego blocks: the players, the bots, the sizes, the actions, and when the game ends. |
| `game`: [`snapshot`](interaction4/game/snapshot-pseudocode.md) | Turns a game into plain data that a client can write down, and checks and reads it when the game comes back. |
| `replay`: [`replay-log`](interaction4/replay/replay-log-pseudocode.md) | Holds what is needed to play a game again: its seed, its settings, when it started, and what happened, in order. It is secret until the game is over. |
| `replay`: [`replay`](interaction4/replay/replay-pseudocode.md) | Plays a game again from its log, up to any event, so a client can show it step by step. |
| [`bot`](interaction4/bot/bot-pseudocode.md) | Picks a random move for a bot, a player that the Engine plays. A bot can also take the place of a player who went away. |
| `action`: [`action`](interaction4/action/action-pseudocode.md) | Defines what every action has in common: who must act, who submits the move, whether there is a choice, and what is required next. |
| `action`: [`guess`](interaction4/action/guess-pseudocode.md) | Checks a player's guess, requires the other players to respond, and decides who knows what about its outcome. |
| `action`: [`guessing-response`](interaction4/action/guessing-response-pseudocode.md) | Decides how a player may respond to a guess: show one matching item or skip. |
| `action`: [`final-answer`](interaction4/action/final-answer-pseudocode.md) | Judges a player's single final answer, and says who wins or is eliminated. |
| `item`: [`item-collection`](interaction4/item/item-collection-pseudocode.md) | Defines the sets of items and keeps subsets from overlapping. |
| `item`: [`item-distribution`](interaction4/item/item-distribution-pseudocode.md) | Draws the Final Answer Set and gives each player a Player Set. A game has from 2 to 8 players. |
| [`randomness`](interaction4/randomness/randomness-pseudocode.md) | Makes every random choice: picks distinct items, puts a list in random order, and picks one of a list. A game starts from a secret seed, so it can be repeated exactly, and nobody can work out that seed from what they see. |
| [`match`](interaction4/match/match-pseudocode.md) | Holds the players and the finished turns, says when there is a winner, and gives each player only what they may know. |
| `turn`: [`turn`](interaction4/turn/turn-pseudocode.md) | Defines what every turn has in common: who must act now, what happens with a move, when the turn is over, and what comes next. |
| `turn`: [`main-turn`](interaction4/turn/main-turn-pseudocode.md) | Plays one main action of any kind: checks its move, waits for its sub turn if it has one, and applies its outcome to the match. |
| `turn`: [`sequential-main-turn`](interaction4/turn/sequential-main-turn-pseudocode.md) | Defines `SequentialMainTurn`, "I go, you go": one player must act, and then the next one. |
| `turn`: [`sub-turn`](interaction4/turn/sub-turn-pseudocode.md) | Runs any chained action, one player at a time. Today, the responses to one guess. |
| [`scale-run`](interaction4/scale-run/scale-run-pseudocode.md) | Only for testing. Plays the same game with many sizes, and reports how each one went. It holds no game rules. |

The terms used here are defined in [vocabulary.md](../vocabulary.md).
