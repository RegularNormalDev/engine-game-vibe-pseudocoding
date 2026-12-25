# Delivery 4

Delivery 4 starts from the output of delivery 3. It works on a real turn mechanism, and on the most basic Engine Wrapper, which starts a match from the game settings and holds its state.

The idea behind it is "functional core, imperative shell": the rules are pure functions, and only the wrapper around them holds state.

**Starting point:** the [engine purity map](https://claude.ai/artifact/CHFFe3GpRSnx7yfHDdyga9#layers) shows, for the output of delivery 3, which functions are pure and where the state is.

| Interaction | What it did |
|---|---|
| [1](interaction1/intent.md) | Started from the output of delivery 3 and made the rules pure: a move now returns a new match and leaves the old one as it was. The game plays the same. |

Interaction 1 is the current output.

| Module | What it does |
|---|---|
| [`action`](interaction1/action/action-pseudocode.md) | Defines what every action has in common: who must act, who submits the move, whether there is a choice, and what is required next. |
| [`guess`](interaction1/guess/guess-pseudocode.md) | Checks a player's guess, requires the other players to respond, and decides who knows what about its outcome. |
| [`guessing-response`](interaction1/guessing-response/guessing-response-pseudocode.md) | Decides how a player may respond to a guess: show one matching item or skip. |
| [`final-answer`](interaction1/final-answer/final-answer-pseudocode.md) | Judges a player's single final answer and gives the win or lose outcome. |
| [`item-collection`](interaction1/item-collection/item-collection-pseudocode.md) | Defines the sets of items and keeps subsets from overlapping. |
| [`randomness`](interaction1/randomness/randomness-pseudocode.md) | Picks distinct items at random from the Global Item Set. |
| `turn`: [`turn-flow`](interaction1/turn/turn-flow-pseudocode.md) | Runs the main turns of a match, each with a guess or a Final Answer, until there is one winner. Gives each player only what they may know. |
| `turn`: [`sub-turn`](interaction1/turn/sub-turn-pseudocode.md) | Runs the responses to one guess, starting with the player after the guesser. |
| `config`: [`isolated-config`](interaction1/config/isolated-config-pseudocode.md) | Only for testing. Runs one flow per scenario, at different scales: Final Answer, guessing response or guess. It holds no game rules. |
| `config`: [`connected-config`](interaction1/config/connected-config-pseudocode.md) | Only for testing. Runs one whole match per scenario, at different scales, between a client and random opponents. It holds no game rules. |
| `config`: [`item-distribution`](interaction1/config/item-distribution-pseudocode.md) | Draws the Final Answer Set and gives each player a Player Set. |

The terms used here are defined in [vocabulary.md](../vocabulary.md).
