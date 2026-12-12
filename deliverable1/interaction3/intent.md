# Interaction 3: intent

## 1. Goal

Introduce turn-based play. Players take turns in order, from position 1 to N, and a `final-answer` decides the outcome of each turn. The modules stay client-agnostic so they can later be assembled like LEGO blocks.

## 2. Priorities

1. Correct turn order with no wrap-around, and skipping of eliminated players.
2. The win and lose rules, owned by `final-answer`.
3. Test cases written before the pseudocode (TDD).

## 3. Modules

| Module | Change | Summary |
|---|---|---|
| `final-answer` | Modified | Kept `evaluateFinalAnswer` (T1 to T12). Added `resolveFinalAnswer` (Won or Lost) and `resolveLastRemaining` (Won with one player left, otherwise Undecided), tests W1 to W5. |
| `randomness` | Unchanged | Copied from interaction 2. Used by opponents to produce answers. |
| `turn-flow` | Created | `Player { position, status }`, `startMatch`, `currentPlayer`, `advance`, `isOver`, `playTurn`. Tests F1 to F11. |

## 4. Decisions

- **D1. Module name.** `turn-flow`.
- **D2. Win and lose rules belong to `final-answer`.** `turn-flow` applies the outcome but does not decide it.
- **D3. Wrong answer eliminates.** A wrong final answer sets the player to `Eliminated`, and the game continues.
- **D4. Last player wins automatically.** When one `Active` player remains, that player wins without answering. If the last `Active` player answers wrong, no player is left and the match ends with no winner.
- **D5. Linear order.** Turns go from position 1 to N with no wrap-around. A cyclic main turn is deferred.
- **D6. Player is minimal.** `Player` holds `position` and `status` only. Name and other data go into a separate module later.
- **D7. Client-agnostic.** No module models a client. Every player's answer enters `playTurn` the same way.
- **D8. Opponents use randomness.** Opponent answers come from `pickRandomItems` in `randomness`, passed in by the caller.
- **D9. Each player answers once.** An eliminated player never answers again.
- **D10. Reaching position N is the last turn.** The match ends after position N answers. The user confirmed that players before N cannot still be `Active` when N is reached, so no separate rule is needed.
- **D11. Deliberately left out:** player names, scoring, time limits, cyclic turns, and how items are shown.
