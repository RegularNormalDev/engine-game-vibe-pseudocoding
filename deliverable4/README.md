# Delivery 4

Delivery 4 starts from the output of delivery 3. It works on a real turn mechanism, and on `GameSession`, the most basic version of what starts a game from its settings and holds its state.

The idea behind it is "functional core, imperative shell": the rules are pure functions, and only `GameSession`, around them, holds state.

**Starting point:** the [engine purity map](https://claude.ai/artifact/CHFFe3GpRSnx7yfHDdyga9#layers) shows, for the output of delivery 3, which functions are pure and where the state is.

| Interaction | What it did |
|---|---|
| [1](interaction1/intent.md) | Started from the output of delivery 3 and made the rules pure: a move now returns a new match and leaves the old one as it was. The game plays the same. |
| [2](interaction2/intent.md) | Added a blueprint for every type of turn, and `SequentialMainTurn`, "I go, you go": random positions, optional time limits, and what happens when the time runs out. The match, the main turn and the sub turn now have their own files, a sub turn works for any chained action, and a new main action needs no change in the main turn. |
| [3](interaction3/intent.md) | Added `GameSession`, the door of the Engine: a client starts a game from its settings, sends moves and asks for views. The settings are like Lego blocks, and a client can add its own main actions. One action can also be played on its own, as a tutorial or a test. |

Interaction 3 is the current output.

| Module | What it does |
|---|---|
| [`game-session`](interaction3/game-session/game-session-pseudocode.md) | The door of the Engine, and the only part with state. Starts a game, applies the moves of the players and the time limits, and gives each player only their own view. |
| [`game-settings`](interaction3/game-settings/game-settings-pseudocode.md) | What a client chooses before a game starts, like Lego blocks. Gives two games ready to play: a whole match, and one action on its own. |
| [`action`](interaction3/action/action-pseudocode.md) | Defines what every action has in common: who must act, who submits the move, whether there is a choice, and what is required next. |
| [`guess`](interaction3/guess/guess-pseudocode.md) | Checks a player's guess, requires the other players to respond, and decides who knows what about its outcome. |
| [`guessing-response`](interaction3/guessing-response/guessing-response-pseudocode.md) | Decides how a player may respond to a guess: show one matching item or skip. |
| [`final-answer`](interaction3/final-answer/final-answer-pseudocode.md) | Judges a player's single final answer, and says who wins or is eliminated. |
| [`item-collection`](interaction3/item-collection/item-collection-pseudocode.md) | Defines the sets of items and keeps subsets from overlapping. |
| [`item-distribution`](interaction3/item-distribution/item-distribution-pseudocode.md) | Draws the Final Answer Set and gives each player a Player Set. A game has from 2 to 8 players. |
| [`randomness`](interaction3/randomness/randomness-pseudocode.md) | Picks distinct items at random from the Global Item Set, and puts a list in random order. |
| [`match`](interaction3/match/match-pseudocode.md) | Holds the players and the finished turns, says when there is a winner, and gives each player only what they may know. |
| `turn`: [`turn`](interaction3/turn/turn-pseudocode.md) | Defines what every turn has in common: who must act now, what happens with a move, when the turn is over, and what comes next. |
| `turn`: [`main-turn`](interaction3/turn/main-turn-pseudocode.md) | Plays one main action of any kind: checks its move, waits for its sub turn if it has one, and applies its outcome to the match. |
| `turn`: [`sequential-main-turn`](interaction3/turn/sequential-main-turn-pseudocode.md) | Defines `SequentialMainTurn`, "I go, you go": one player must act, and then the next one. |
| `turn`: [`sub-turn`](interaction3/turn/sub-turn-pseudocode.md) | Runs any chained action, one player at a time. Today, the responses to one guess. |
| `config`: [`isolated-config`](interaction3/config/isolated-config-pseudocode.md) | Only for testing. Runs one flow per scenario, at different scales: Final Answer, guessing response or guess. It holds no game rules. |
| `config`: [`connected-config`](interaction3/config/connected-config-pseudocode.md) | Only for testing. Runs one whole match per scenario, at different scales, between a client and random opponents. It holds no game rules. |

The terms used here are defined in [vocabulary.md](../vocabulary.md).
