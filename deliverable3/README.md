# Delivery 3

Delivery 3 starts from the output of delivery 2. It builds the generic action, then the guess, and connects the modules.

Time limits and players who leave are left for another delivery.

**To review in the next delivery:** `turn` and `config` were created to make this delivery playable. `turn-flow`, `sub-turn` and `item-distribution` hold engine rules in their simplest form. `isolated-config` and `connected-config` are only for testing. Section 1 of each of these files says which parts are which.

| Interaction | What it did |
|---|---|
| [1](interaction1/intent.md) | Added `action`, the blueprint every action follows, and described `final-answer` and `guessing-response` with it. |
| [2](interaction2/intent.md) | Added `guess`, the action of asking the other players about items, with a private outcome. The Global Item Set now has at least 3 items. |
| [3](interaction3/intent.md) | Renamed `config` to `isolated-config` and gave it three separate flows to test: Final Answer, guessing response and guess. The player after the guesser now responds first. |
| [4](interaction4/intent.md) | Added `connected-config`, where a client plays a whole match: on each turn a guess or a Final Answer, until there is one winner. Two modules now have more than one file: `turn` has `turn-flow` and the new `sub-turn`, and `config` has the two configs and `item-distribution`. At the end, the vocabulary was reviewed and the names now follow it. |

Interaction 4 is the current output. To check its test cases, see the [test case review](https://claude.ai/artifact/Nfrc1HYx596RknoB7Pnsof).

| Module | What it does |
|---|---|
| [`action`](interaction4/action/action-pseudocode.md) | Defines what every action has in common: who must act, who submits the move, whether there is a choice, and what is required next. |
| [`guess`](interaction4/guess/guess-pseudocode.md) | Checks a player's guess, requires the other players to respond, and decides who knows what about its outcome. |
| [`guessing-response`](interaction4/guessing-response/guessing-response-pseudocode.md) | Decides how a player may respond to a guess: show one matching item or skip. |
| [`final-answer`](interaction4/final-answer/final-answer-pseudocode.md) | Judges a player's single final answer and gives the win or lose outcome. |
| [`item-collection`](interaction4/item-collection/item-collection-pseudocode.md) | Defines the sets of items and keeps subsets from overlapping. |
| [`randomness`](interaction4/randomness/randomness-pseudocode.md) | Picks distinct items at random from the Global Item Set. |
| `turn`: [`turn-flow`](interaction4/turn/turn-flow-pseudocode.md) | Runs the main turns of a match, each with a guess or a Final Answer, until there is one winner. Gives each player only what they may know. |
| `turn`: [`sub-turn`](interaction4/turn/sub-turn-pseudocode.md) | Runs the responses to one guess, starting with the player after the guesser. |
| `config`: [`isolated-config`](interaction4/config/isolated-config-pseudocode.md) | Only for testing. Runs one flow per scenario, at different scales: Final Answer, guessing response or guess. It holds no game rules. |
| `config`: [`connected-config`](interaction4/config/connected-config-pseudocode.md) | Only for testing. Runs one whole match per scenario, at different scales, between a client and random opponents. It holds no game rules. |
| `config`: [`item-distribution`](interaction4/config/item-distribution-pseudocode.md) | Draws the Final Answer Set and gives each player a Player Set. |

The terms used here are defined in [vocabulary.md](../vocabulary.md).
