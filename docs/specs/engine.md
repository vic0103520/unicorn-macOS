# Engine Logic and State Transitions

`Engine` is Unicorn's deterministic state machine. `processKey(keyCode:)` guards inactive input, delegates active input to the pure `reduce(state:keyCode:)` function, stores the next `EngineState`, and returns ordered `EngineAction` values.

## Inputs, Actions, and Trie

- **`KeyCode`:** Normalized input produced from `NSEvent`: `.up` (126), `.down` (125), `.left` (123), `.right` (124), `.backspace` (51), `.enter` (Return 36 or keypad Enter 76), or `.chars(String)`.
- **`EngineAction`:** Ordered intents executed by `InputController`:
  - `.sync` — update marked text and candidate-panel visibility from `EngineState`.
  - `.navigate(CandidateNavigation)` — move candidate selection (`.up`, `.down`, `.pageUp`, `.pageDown`).
  - `.commit(String)` — insert final text and hide the candidate panel.
  - `.reject` — return the original event to macOS.
- **`Trie`:** Immutable lookup tree decoded from [`unicorn/keymap.json`](../../unicorn/keymap.json). Each JSON node maps `">>"` to `candidates: [String]?` and single-character keys to `children: [Character: Trie]`; multi-character keys other than `">>"` are ignored.

## State

`EngineState` holds the complete composition state:

- **`path`:** Traversed `Trie` nodes starting with `[root]`. Activation puts `"\\"` in `buffer` without advancing `path`.
- **`buffer`:** Raw text for the current segment, including its leading `"\\"`.
- **`committedPrefix`:** Symbols accumulated by soft commits during the current composition.
- **`active`:** Whether Unicorn is capturing input.
- **`candidateWindow`:** Current `candidates`, `selectedIndex`, `firstVisibleIndex`, and `pageSize` (9).
- **`history`:** Prior `EngineState` snapshots for Backspace undo. Each stored snapshot has its own `history` cleared to prevent recursive growth.

Terminal commits and `deactivate()` replace state with an inactive state (`path: [root]`, `buffer: ""`, `committedPrefix: ""`, `active: false`, `candidateWindow: .empty()`, `history: []`).

## Processing Order

While inactive, `processKey` passes only `.chars("\\")` to `reduce`; all other `KeyCode` values return `[]`.

While active, `reduce` dispatches by `KeyCode`. Character payloads follow the decision tree below:

```mermaid
flowchart TD
  A["Character in .chars"] --> B{"Trie child exists and<br/>buffer.count < 50?"}
  B -- Yes --> C{"No children and<br/>exactly 1 candidate?"}
  C -- Yes --> D["Commit committedPrefix + candidate;<br/>reset"]
  C -- No --> E["Push history; advance path/buffer,<br/>update candidateWindow; .sync"]
  B -- No --> F{"Character is backslash?"}
  F -- Yes --> G{"Candidate selected?"}
  G -- Yes --> H["Push history; append to committedPrefix,<br/>reset path/window, buffer = backslash; .sync"]
  G -- No --> I["Commit committedPrefix + buffer + backslash;<br/>reset"]
  F -- No --> J{"ASCII digit 1-9?"}
  J -- Yes --> K{"Candidate at<br/>firstVisibleIndex + digit - 1?"}
  K -- Yes --> L["Commit committedPrefix + candidate;<br/>reset"]
  K -- No --> M["Keep state; .reject"]
  J -- No --> N["Commit committedPrefix + (selected ?? first ?? buffer),<br/>then .reject; reset"]
```

### Navigation and Controls

- **Up / Down:** Move `selectedIndex` by one within `0..<candidates.count`, shifting `firstVisibleIndex` when needed to keep `selectedIndex` inside `[firstVisibleIndex, firstVisibleIndex + pageSize)`. Return `[.navigate(.up)]` or `[.navigate(.down)]`.
- **Left / Right:** Move `firstVisibleIndex` by `pageSize` (9) and update `selectedIndex`. Page down selects the new `firstVisibleIndex`, or clamps to the last candidate with `firstVisibleIndex = max(0, count - pageSize)`. Page up floors `firstVisibleIndex` at `0` and preserves `selectedIndex - firstVisibleIndex`, except that when `selectedIndex < pageSize` and the new `firstVisibleIndex` is `0`, `selectedIndex` becomes `0` (clamped to `count - 1`). Return `[.navigate(.pageUp)]` or `[.navigate(.pageDown)]`. (On an empty candidate list, Up/Down leave state unchanged while Left/Right set `selectedIndex` to `-1`, leaving no candidate selected.)
- Navigation updates `candidateWindow` without pushing a `history` snapshot.
- **Enter** and **Backspace** follow the rules in [Activation and Deactivation](activation.md).

### Character Payloads

`.chars(string)` reduces one character at a time, threading state and concatenating returned actions. If an earlier character deactivates the engine, a subsequent character in the same payload sees the inactive state (only `"\\"` re-activates; any other character returns `.reject`).

For each character while active, rules run in this order:

1. **Trie continuation:** Requires `buffer.count < 50` and a matching child on `currentNode`.
   - If the child has no children and `candidates?.count == 1`, resets state and returns `[.commit(committedPrefix + candidate)]`.
   - Otherwise, appends the child to `path` and the character to `buffer`, builds a new `CandidateWindow(candidates: nextNode.candidates ?? [], selectedIndex: 0, firstVisibleIndex: 0, pageSize: 9)`, pushes the prior state to `history`, and returns `[.sync]`. A leaf with multiple candidates stays active here for selection.
2. **Backslash handling:** Runs only if trie continuation did not match and the character is `"\\"`.
3. **Numeric selection:** Runs only if trie continuation did not match and the character is an ASCII digit `1`–`9`.
4. **Invalid-input fallback:** Runs for any remaining character.

Because trie continuation runs first, a `"\\"` or digit `1`–`9` that exists as a child of `currentNode` extends the sequence instead of triggering its special handler.

### Backslash Handling

When trie continuation fails for `"\\"`:

- **Candidate selected (soft commit):** Appends `selectedCandidate` to `committedPrefix`, resets `path` to `[root]` and `candidateWindow` to empty, sets `buffer` to `"\\"`, keeps `active = true`, pushes the prior state to `history`, and returns `[.sync]`.
- **No candidate selected (hard commit):** Resets state and returns `[.commit(committedPrefix + buffer + "\\")]`. The backslash is included in the committed text and not rejected.

### Numeric Selection

When trie continuation fails for a digit `d` in `1...9`, the engine computes `index = firstVisibleIndex + d - 1`:

- If `candidates.indices.contains(index)`, resets state and returns `[.commit(committedPrefix + candidates[index])]`.
- Otherwise, leaves state unchanged and returns `[.reject]`.

### Invalid-Input Fallback

For any remaining non-continuing character:

- Selects `selectedCandidate ?? candidates.first ?? buffer`.
- Resets state and returns `[.commit(committedPrefix + resolution), .reject]`.

## History

- **Depth cap:** `MAX_HISTORY_DEPTH = 100`. Pushing past 100 drops the oldest snapshot.
- **Snapshots pushed on:** activation, non-auto-committing trie step, and soft commit.
- **No snapshot pushed on:** navigation, single-candidate leaf auto-commit, terminal commit, rejected digit, invalid-input fallback, and `deactivate()`.
- Backspace restore and fallback deactivation rules are defined in [Activation and Deactivation](activation.md#backspace).

## Runtime Bounds

- **`MAX_BUFFER_LENGTH = 50`:** Maximum `buffer` length, including the leading `"\\"`. Trie continuation checks `buffer.count < 50`; once `buffer` reaches 50 characters, the next character cannot extend the trie and enters backslash handling, numeric selection, or invalid-input fallback.
- **`MAX_HISTORY_DEPTH = 100`:** Maximum snapshots retained in `history`.
- **`pageSize = 9`:** Candidate page size used for Left/Right paging and `1`–`9` selection.
