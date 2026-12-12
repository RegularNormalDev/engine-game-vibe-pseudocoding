# Interaction 2: intent

## 1. Goal

Build the most basic behavior of the `randomness` module: pick one or N distinct items at random from the global unique set of items. The `final-answer` module will receive a subset chosen this way.

## 2. Priorities

1. Every selection is a valid, duplicate-free subset of the global set, with a uniform chance for each item.
2. Test cases written before the pseudocode (TDD).
3. Randomness is injected so the rule stays deterministic in tests and portable to any language.

## 3. Modules

| Module | Change | Summary |
|---|---|---|
| `randomness` | Created | `pickRandomItems(globalItemSet, count, randomInteger)` returns `count` distinct items, or `Invalid` when `count` is outside `1..size`. Test cases T1 to T9 are in `randomness/randomness-pseudocode.md`. |

`interaction1` is unchanged.

## 4. Decisions

- **D1. Count range.** `count` must be between 1 and the size of the global set. Values outside that range are `Invalid`. Reason: a selection can be neither empty nor larger than the set.
- **D2. Partial Fisher-Yates.** Selection uses a partial shuffle. Each item is equally likely, and no item repeats. Reason: a correct, simple, and standard way to get a uniform subset.
- **D3. Injected randomness.** The random source is a parameter, `randomInteger(low, high)`. Reason: makes tests deterministic and keeps the module free of language-specific libraries.
- **D4. Random order.** The selection order is random. Reason: the final answer ignores order (`interaction1`), so no caller should rely on it.
- **D5. No state change.** The global set is copied and never modified. Reason: each round can draw from the same global set.
- **D6. Deliberately left out:** choosing items by rarity or weight, and how a round is started.
