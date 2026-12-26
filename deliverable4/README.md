# Delivery 4

Delivery 4 starts from the output of delivery 3. It works on a real turn mechanism, and on `GameSession`, the most basic version of what starts a game from its settings and holds its state.

The idea behind it is "functional core, imperative shell": the rules are pure functions, and only `GameSession`, around them, holds state.

**Where the state is:** the [engine purity map](https://claude.ai/artifact/CHFFe3GpRSnx7yfHDdyga9#layers) shows which functions are pure and where the state is now. It also compares that with the end of delivery 3, the starting point.

| Interaction | What it did |
|---|---|
| [1](interaction1/intent.md) | Started from the output of delivery 3 and made the rules pure: a move now returns a new match and leaves the old one as it was. The game plays the same. |
| [2](interaction2/intent.md) | Added a blueprint for every type of turn, and `SequentialMainTurn`, "I go, you go": random positions, optional time limits, and what happens when the time runs out. The match, the main turn and the sub turn now have their own files, a sub turn works for any chained action, and a new main action needs no change in the main turn. |
| [3](interaction3/intent.md) | Added `GameSession`, the door of the Engine: a client starts a game from its settings, sends moves and asks for views. The settings are like Lego blocks, and a client can add its own main actions. One action can also be played on its own, as a tutorial or a test. |
| [4](interaction4/intent.md) | One kind of game: bots, a number of main turns, chosen positions and showing every set at the end are now blocks of the settings. So a client builds its own tutorials and tests, or plays a whole match offline, and the two test configs are gone. `scale-run` keeps the scale runs, with one mechanism for every game. Files about the same concept now share a folder. |
| [5](interaction5/intent.md) | Made every rule truly pure. A game starts from a seed, and the match keeps the random state as plain data, so no function receives random numbers from outside any more. The same seed and the same calls always give the same game, and a copy of a game goes on exactly like the original. A later interaction can build saved games on that. The game plays the same. |

Interaction 5 is the output of this delivery. To check its test cases, see the [test case review](https://claude.ai/artifact/Y7gSQDTuz5ZDyD4noYnh9T).

**How the modules fit together:**

```mermaid
flowchart TD
    client(["Client"])
    ownAction["a main action<br/>that a client adds"]

    subgraph gameFolder["game"]
        session["game-session<br/>the only part with state"]
        settings["game-settings"]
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
    client -->|"starts a game, sends moves, asks for views"| session
    client -.->|"can add"| ownAction
    session -->|"checks the settings"| settings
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
| `game`: [`game-session`](interaction5/game/game-session-pseudocode.md) | The door of the Engine, and the only part with state. Starts a game, applies the moves of the players and the time limits, and gives each player only their own view. |
| `game`: [`game-settings`](interaction5/game/game-settings-pseudocode.md) | What a client chooses before a game starts, like Lego blocks: the players, the bots, the sizes, the actions, and when the game ends. |
| [`bot`](interaction5/bot/bot-pseudocode.md) | Picks a random move for a bot, a player that the Engine plays. |
| `action`: [`action`](interaction5/action/action-pseudocode.md) | Defines what every action has in common: who must act, who submits the move, whether there is a choice, and what is required next. |
| `action`: [`guess`](interaction5/action/guess-pseudocode.md) | Checks a player's guess, requires the other players to respond, and decides who knows what about its outcome. |
| `action`: [`guessing-response`](interaction5/action/guessing-response-pseudocode.md) | Decides how a player may respond to a guess: show one matching item or skip. |
| `action`: [`final-answer`](interaction5/action/final-answer-pseudocode.md) | Judges a player's single final answer, and says who wins or is eliminated. |
| `item`: [`item-collection`](interaction5/item/item-collection-pseudocode.md) | Defines the sets of items and keeps subsets from overlapping. |
| `item`: [`item-distribution`](interaction5/item/item-distribution-pseudocode.md) | Draws the Final Answer Set and gives each player a Player Set. A game has from 2 to 8 players. |
| [`randomness`](interaction5/randomness/randomness-pseudocode.md) | Makes every random choice: picks distinct items, puts a list in random order, and picks one of a list. A game starts from a seed, so it can be repeated exactly. |
| [`match`](interaction5/match/match-pseudocode.md) | Holds the players and the finished turns, says when there is a winner, and gives each player only what they may know. |
| `turn`: [`turn`](interaction5/turn/turn-pseudocode.md) | Defines what every turn has in common: who must act now, what happens with a move, when the turn is over, and what comes next. |
| `turn`: [`main-turn`](interaction5/turn/main-turn-pseudocode.md) | Plays one main action of any kind: checks its move, waits for its sub turn if it has one, and applies its outcome to the match. |
| `turn`: [`sequential-main-turn`](interaction5/turn/sequential-main-turn-pseudocode.md) | Defines `SequentialMainTurn`, "I go, you go": one player must act, and then the next one. |
| `turn`: [`sub-turn`](interaction5/turn/sub-turn-pseudocode.md) | Runs any chained action, one player at a time. Today, the responses to one guess. |
| [`scale-run`](interaction5/scale-run/scale-run-pseudocode.md) | Only for testing. Plays the same game with many sizes, and reports how each one went. It holds no game rules. |

The terms used here are defined in [vocabulary.md](../vocabulary.md).
