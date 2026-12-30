# CLAUDE.md

## Project purpose

This project designs the **core of a game as language-agnostic pseudocode**. No technology choices, frameworks, or infrastructure are made here. The pseudocode is the specification that any AI agent or developer can later implement in any language (JavaScript, TypeScript, Python, Java, C#, Rust, Go, or others).

**Only create or edit `CLAUDE.md` and the pseudocode/intent files described below. Do not create source code, build files, or config files unless the user explicitly asks.**

## Engineering principles

Follow these practices when designing and writing the pseudocode:

- **Clean Code**: meaningful names, small single-purpose functions, no duplication, clear control flow.
- **TDD**: for each behavior, write the test-case pseudocode (given / when / then) before the behavior itself.
- **DDD**: model the game with a ubiquitous language. Name modules after domain concepts, keep rules inside domain objects, and separate the core domain from any I/O or presentation concerns.
- **Functional core, imperative shell**: the rules are pure functions over plain records. They receive what they need, return the result, and change nothing they receive. Only `GameSession`, around them, holds state.
- **XP**: work in small, incremental steps. Prefer the simplest design that passes the current tests (YAGNI). Refactor as soon as the design shows friction.

## Folder structure

Keep the structure flat and simple. Avoid nested sub-folders and extra files.

Interactions are grouped by delivery. Each delivery is a root folder `deliverableN/`, and each interaction is one folder inside it. Each interaction contains the modules touched in that step, plus a single `intent.md`:

```
deliverableN/
    interactionN/
        moduleX/
            moduleX-pseudocode.md
        moduleY/
            moduleY-pseudocode.md
        intent.md
```

- Each deliverable has a `README.md` in its root folder that summarizes the deliverable. The last interaction of a deliverable is its output.

- `moduleX-pseudocode.md` holds the module's pseudocode, including its test cases. A module may have more than one file, each named after what it holds and with its own test cases. For example, the module `turn` has `turn-pseudocode.md`, `main-turn-pseudocode.md`, `sequential-main-turn-pseudocode.md` and `sub-turn-pseudocode.md`.
- Files about the same concept share one module folder. A module with only one file is fine.
- **Every interaction must contain a copy of every `*-pseudocode.md` from the previous interaction**, even if it is unchanged, except a module that the user decided to remove. Duplicates are expected. Each interaction folder is then complete on its own.
- A module file may be **created** or **modified** in an interaction. Never delete a previous interaction's files. Each interaction is a snapshot of the decisions taken at that point.
- Modules are named in the ubiquitous language of the domain (for example `combat`, `inventory`, `turn-order`).
- Every folder inside an interaction is a module. Do not create helper, tool, or scenario folders; a client or test tool is a module too (for example `scale-run`).

## intent.md

Every interaction must have an `intent.md` that records:

1. **Goal**: what this interaction set out to achieve.
2. **Priorities**: what was chosen first and why.
3. **Modules**: which modules were created or modified, and what changed.
4. **Decisions**: domain rules, trade-offs, and anything deliberately left out.

Do not add an open-questions section. Ask the user during execution when a question comes up.

This file is how the project remembers what was prioritized and how the system was shaped. Keep it short and factual.

## Pseudocode conventions

- Use plain, language-neutral pseudocode: `function`, `if/else`, `for each`, `return`, `assert`. No language-specific syntax, libraries, or types beyond simple descriptions.
- Structure each module file as:
  1. **Responsibility**: one sentence in domain language.
  2. **Test cases**: given / when / then, written before the behavior.
  3. **Pseudocode**: the implementation of the behavior.
- Describe data as plain records, for example `Player { name, health, position }`.
- **Copies**: changing a copy never changes the original, or the other way around. `copy of match with currentPosition: 2` is a new match where only that value is different. The original stays as it was.
- **Order**: a list always keeps the order in which it was made, because a random number picks a place in the list, not an item. When a rule says that order does not matter, it is only about comparing items.

## Working agreement

- Start each interaction by reading the previous `intent.md` and the relevant module files.
- Work in one small step at a time, then update `intent.md`.
- Ask the user when a domain rule is ambiguous instead of guessing.
- When a language is later chosen for implementation, the pseudocode is the source of truth. Changes go into the pseudocode first.

## Git flow

- `main` holds the released deliveries. `develop` holds the published ones, which the engine follows. Never commit directly to either.
- Make a delivery on a branch `deliveryN` from `develop`. When it is finished, open a pull request into `develop`: merging it publishes the delivery. Keep the `deliveryN` branches, because the README links to them.
- Any other change goes on a branch `docs/<name>` or `bugfix/<name>`, with a pull request into `develop`.
- The user merges every pull request, always with a merge commit. The engine records the exact commit it follows, and a squash or a rebase would replace that commit.
- **Release**, only when the user asks, after the client plays the delivery with success. Release the commit that the engine records, not the latest `develop`, which may already have the next delivery. Make a branch `release/0.0.N` at that commit and open a pull request into `main`. After it is merged, tag the merge commit `v0.0.N` and create the GitHub release.

### Loopholes

A loophole is a rule that is missing, ambiguous or contradictory, found while the engine or a client is built.

1. The agent that finds it stops and opens an issue here with the label `loophole`: the module, the test case or rule, and what is unclear. It does not decide the rule.
2. The user decides.
3. The fix is one more interaction of the same delivery. A finished interaction never changes.
4. Make its branch, `bugfix/<name>`, from the commit that the engine records, so that it does not bring the next delivery with it. Open a pull request into `develop` that names the issue, and close the issue after the merge.
5. If the next delivery already started, bring the decision into it as an interaction too.

## Vocabulary

`vocabulary.md`, at the root, holds the shared terms and naming rules of the engine. Read it before naming anything. Add or change a term there before using it in pseudocode.
