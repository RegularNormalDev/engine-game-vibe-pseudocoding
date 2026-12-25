# Delivery 4

Delivery 4 starts from the output of delivery 3. It works on a real turn mechanism, and on the most basic Engine Wrapper, which starts a match from the game settings and holds its state.

The idea behind it is "functional core, imperative shell": the rules are pure functions, and only the wrapper around them holds state.

**Starting point:** the [engine purity map](https://claude.ai/artifact/CHFFe3GpRSnx7yfHDdyga9#layers) shows, for the output of delivery 3, which functions are pure and where the state is.

| Interaction | What it did |
|---|---|
| [1](interaction1/intent.md) | Started from the output of delivery 3 and made the rules pure: a move now returns a new match and leaves the old one as it was. The game plays the same. |
| [2](interaction2/intent.md) | Added a blueprint for every type of turn, and `SequentialMainTurn`, "I go, you go": random positions, optional time limits, and what happens when the time runs out. The match, the main turn and the sub turn now have their own files, a sub turn works for any chained action, and a new main action needs no change in the main turn. |

Interaction 2 is the current output.

| Module | What it does |
|---|---|
| [`action`](interaction2/action/action-pseudocode.md) | Defines what every action has in common: who must act, who submits the move, whether there is a choice, and what is required next. |
| [`guess`](interaction2/guess/guess-pseudocode.md) | Checks a player's guess, requires the other players to respond, and decides who knows what about its outcome. |
| [`guessing-response`](interaction2/guessing-response/guessing-response-pseudocode.md) | Decides how a player may respond to a guess: show one matching item or skip. |
| [`final-answer`](interaction2/final-answer/final-answer-pseudocode.md) | Judges a player's single final answer, and says who wins or is eliminated. |
| [`item-collection`](interaction2/item-collection/item-collection-pseudocode.md) | Defines the sets of items and keeps subsets from overlapping. |
| [`randomness`](interaction2/randomness/randomness-pseudocode.md) | Picks distinct items at random from the Global Item Set, and puts a list in random order. |
| [`match`](interaction2/match/match-pseudocode.md) | Holds the players and the finished turns, says when there is a winner, and gives each player only what they may know. |
| `turn`: [`turn`](interaction2/turn/turn-pseudocode.md) | Defines what every turn has in common: who must act now, what happens with a move, when the turn is over, and what comes next. |
| `turn`: [`main-turn`](interaction2/turn/main-turn-pseudocode.md) | Plays one main action of any kind: checks its move, waits for its sub turn if it has one, and applies its outcome to the match. |
| `turn`: [`sequential-main-turn`](interaction2/turn/sequential-main-turn-pseudocode.md) | Defines `SequentialMainTurn`, "I go, you go": one player must act, and then the next one. |
| `turn`: [`sub-turn`](interaction2/turn/sub-turn-pseudocode.md) | Runs any chained action, one player at a time. Today, the responses to one guess. |
| `config`: [`isolated-config`](interaction2/config/isolated-config-pseudocode.md) | Only for testing. Runs one flow per scenario, at different scales: Final Answer, guessing response or guess. It holds no game rules. |
| `config`: [`connected-config`](interaction2/config/connected-config-pseudocode.md) | Only for testing. Runs one whole match per scenario, at different scales, between a client and random opponents. It holds no game rules. |
| `config`: [`item-distribution`](interaction2/config/item-distribution-pseudocode.md) | Draws the Final Answer Set and gives each player a Player Set. |

The terms used here are defined in [vocabulary.md](../vocabulary.md).
