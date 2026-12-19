# Interaction 1: intent

## 1. Goal

Create a generic action, and check that it fits `final-answer` and `guessing-response` before the guess is built on it.

## 2. Priorities

1. The generic `action` comes first, so that the guess starts from a tested blueprint.
2. Then the two modules that already exist are described as actions, to prove that the blueprint fits.
3. Playing the actions in turns comes last in the delivery, because `turn-flow` and `config` are only here to test the main modules.

## 3. Modules

| Module | Change | Responsibility |
|---|---|---|
| `action` | Created | What every action has in common: who must act, who submits the move, whether there is a choice, and which action is required next. |
| `final-answer` | Modified: section 6 describes it as an action | Judges a player's single final answer and gives the outcome. |
| `guessing-response` | Modified: section 5 describes it as an action | Decides the allowed responses to a guess and rejects any other. |
| `turn-flow` | Unchanged | Turn order, elimination and the end of a match or a guessing response round. |
| `config` | Unchanged | Builds and runs scenarios for one flow at a time. |
| `item-collection` | Unchanged | Defines the global set, its subsets and the remaining set, and keeps them from overlapping. |
| `randomness` | Unchanged | Picks distinct items at random from the global set. |

How each action fits the blueprint:

| Action | Main or chained | Move | Active or passive | Requires next |
|---|---|---|---|---|
| `FinalAnswerAction` | main | Final Answer | always active | nothing |
| Guess, in interaction 2 | main | Guess | always active | a guessing response from the other players |
| `GuessingResponseAction` | chained | Response | passive with zero or one matching item, active with more | nothing |

## 4. Decisions

New rules:

- **D25. Action and move.** The action is the step a player takes, and the move is what they submit for it. Every action takes exactly one allowed move. Allowed does not mean correct: an incorrect Final Answer is allowed and loses.
- **D26. Main and chained.** A player picks one main action on their turn: a guess or a Final Answer. A chained action only happens because another action requires it. A kind of action is always one or the other.
- **D27. Sub turn.** A chained action is required from every player except the one whose action requires it, eliminated players included. The main turn waits. Until a player makes the guess, D17 still asks everyone.
- **D28. Active and passive.** Several allowed moves make an `ActiveAction`, exactly one a `PassiveAction`. This is counted each time, never stored in the kind. No rule treats the two differently, but both names are defined so that whoever implements the game, a human or an AI agent, considers the idea.
- **D29. Own moves.** A player still in the match always submits their own move, even in a `PassiveAction`. It keeps the game interactive, and it does not reveal that they had only one option.
- **D30. Eliminated players.** They can stay and watch, but do no main action. They still respond to guesses, because they hold items the others need to rule out. The engine submits the response, picked at random among the allowed ones.
- **D31. No hints from the engine.** The engine never tells the others whether an action was active or passive. It takes the same step with one allowed move or several, so its speed reveals nothing.
- **D32. Each module checks its own moves.** `action` never looks inside a move, so a new kind of action needs no change there.
- **D33. Not an action.** The automatic win of the last remaining player is not an action, because nobody submits a move.
- **D34. Vocabulary at the end.** The new terms are defined in `action` for now. They are reviewed and added to `vocabulary.md` at the end of the delivery.

Rules carried over from delivery 2, unchanged:

- **D1. Exact answer.** One attempt. A correct answer has the same size as the Final Answer Set and every correct item. Order is ignored.
- **D2. Invalid answers are errors.** An empty, duplicated or wrong-size answer, or one with an item not in the global set, raises `InvalidFinalAnswer`, changes no state and eliminates no one.
- **D3. Collections.** Items are plain numbers. The global set has at least 2 items. The Final Answer Set is never empty and is smaller than the global set.
- **D4. Injected randomness.** The random source is a parameter, so runs can be reproduced.
- **D5. Turns.** At least 2 players, position 1 to N, no wrap-around. Each player answers at most once.
- **D6. Exactly one winner.** A correct answer wins and ends the match. A wrong answer eliminates. The last `Active` player wins at once, without answering.
- **D7. Ownership.** `final-answer` decides outcomes, `turn-flow` applies them, `config` holds no game rules. Position 1 is the client, the others are opponents answering at random.
- **D8. Test kinds.** Results, invalid input and precondition failures are listed separately.
- **D9. Subsets.** Every subset has at least one item, is smaller than the global set, and shares no item with another subset.
- **D10. Remaining set.** It is what a partition leaves over, so all sets together match the global set. It is the one set that may be empty. A partition has at least one subset.
- **D11. Kinds of subset.** The Final Answer Set exists at most once and is what `final-answer` judges against. Each player has at most one Player Set, identified by position. New kinds follow D9 and D10.
- **D12. No drawing.** `item-collection` receives items; choosing them at random stays in `randomness`.
- **D13. One source of sets.** `final-answer` and `turn-flow` receive the partition instead of a loose Final Answer Set. The match does not own it.
- **D14. Response to a guess.** With no matching item the responder must skip. With one, they must show it. With several, they show exactly one of their choice. So a skip proves the responder holds none of the guessed items.
- **D15. Guess.** Any number of items from 1 to global size - 1, distinct and from the global set. It may hold items of any set.
- **D16. Choice is an input.** The responder's choice is given to `guessing-response`, which only checks it.
- **D17. Response order.** Players respond to a guess from position 1 to N, with no wrap-around.
- **D18. End of a guessing round.** The first shown item ends it; otherwise it ends after position N. It has no winner, loser or elimination.
- **D19. Isolation.** A guessing round and a final-answer match do not affect each other. The guess is an input; no player makes it yet.
- **D20. One flow per scenario.** The client chooses `FinalAnswer` or `GuessingResponse`. The first has no Player Set, the second no Final Answer Set.
- **D21. Player Sets.** Every player gets the same number of random items. All of them must fit in the global set; what is left stays in the Remaining Set.
- **D22. Generated guess.** `config` draws a chosen number of random items from the whole global set.
- **D23. Moves.** The client's answer or response comes from a function it provides. Opponents act at random among valid moves.
- **D24. Names say their flow.** A function that belongs to one flow carries that flow's name. What both flows use has a neutral name.

What the next interactions start from:

- **Interaction 2, the guess.** `guess` takes over the guess checks that `guessing-response` does today. Until then, a bad guess is only found at the first response.
- **Interaction 3, connecting the modules.** Turns stop after position N today, so a match where everyone guesses would end with no winner, against D6.

Deliberately left out: the guess action, playing actions in turns (`turn-flow` and `config` do not use `action` yet), longer chains of actions, unequal Player Sets, opponent strategy, who sees the shown item, scoring, player names and data, item identity, and presentation. Game flow and time limits, including cyclic turns and players who leave or are slow, belong to another delivery.
