# Activation and Deactivation

## Event Translation and Pass-through

`InputMethodKit` sends key events to the candidate panel first when it is visible. If the panel does not handle an event, `InputMethodKit` sends it to the controller.

`InputController.handle(_:client:)` handles events in this order:

1. Returns `false` if the event is `nil`, the engine fails to load from `keymap.json`, or `KeyCode(event:)` returns `nil`. Translation rejects non-`keyDown` events, Command or Control modifiers, and non-special keys with no `event.characters`. Shift and Option do not prevent translation.
2. Calls `Engine.processKey(keyCode:)` and returns `false` if the action list is empty. For example, an inactive engine returns `[]` with no state change for any `KeyCode` other than `.chars("\\")`.
3. If the list is nonempty but `sender` does not conform to `IMKTextInput`, returns `true` without applying any actions.
4. With an `IMKTextInput` client, applies all actions in order and returns `false` if any action is `.reject`, or `true` otherwise. For example, `.commit` followed by `.reject` inserts the resolved text before returning the original event to macOS.

## Activation

When `Engine` is inactive and receives `.chars("\\")`:

- `active` becomes `true`, `buffer` becomes `"\\"`, `committedPrefix` is `""`, `path` is `[root]`, and `candidateWindow` is empty.
- The prior inactive state is pushed to `history`.
- `Engine` returns `[.sync]`, updating marked text and the candidate panel.

## Commit and Deactivation

A terminal engine commit resets state to inactive (`active = false`, `buffer = ""`, `committedPrefix = ""`, `path = [root]`, `candidateWindow = .empty()`, `history = []`) and returns `.commit(text)`.

### Enter

These rules apply when Enter reaches `Engine.processKey(keyCode:)`:

- **Active, candidate selected:** Terminal commit of `committedPrefix + selectedCandidate`. Enter is consumed and no newline is inserted.
- **Active, no candidate selected, nonempty `buffer`:** Terminal commit of `committedPrefix + buffer`. Enter is consumed and no newline is inserted.
- **Active, no candidate selected, empty `buffer`:** Returns `[.reject]` without resetting state.
- **Inactive:** `processKey` returns `[]` (not consumed). Calling `reduce` directly on an inactive empty state returns `[.reject]`.

### Automatic and Numeric Commits

Character processing determines whether an input commits, stays active, or falls back (see [Processing Order](engine.md#processing-order)):

- **Deactivates via terminal commit:** Single-candidate trie leaf, backslash when no candidate is selected, in-range `1`–`9` selection, and invalid-input fallback (which emits `.commit` then `.reject`).
- **Remains active:** Non-leaf or multi-candidate trie step, soft commit (backslash with a selected candidate), and out-of-range `1`–`9` selection (`.reject`).
- **Double backslash (`\\`):** In the bundled [`keymap.json`](../../unicorn/keymap.json), `\` is a root child with a single candidate (`"\\"`). Typing `\\` from inactive therefore hits the single-candidate leaf rule and commits `"\\"`. Without that keymap entry, the second `\` hits the no-candidate backslash fallback and commits `"\\\\"`.

### Final Candidate Selection

When the panel handles a selection with `1`–`9`, Enter, or a click, `InputMethodKit` calls `InputController.candidateSelected(_:)`. If a client is available, the controller inserts the candidate string without `committedPrefix`, hides the panel, and deactivates the engine.

### Escape

`KeyCode` has no Escape case. An Escape `keyDown` without Command or Control becomes `.chars` only if `event.characters` is not `nil`. It then follows the [character processing rules](engine.md#character-payloads).

## Backspace

When `Engine` is inactive, `processKey` returns `[]` (not consumed); calling `reduce` directly returns `[.reject]`.

When `Engine` is active, Backspace applies the first matching rule and returns `[.sync]`:

1. **Nonempty `history`:** Pops and restores the most recent `EngineState` snapshot, retaining the remaining `history`. Restoring the pre-activation snapshot deactivates the composition.
2. **Empty `history`, nonempty `buffer`:** Removes the last character from `buffer` and, when `path.count > 1`, removes the last node from `path`.
   - If both the resulting `buffer` and `committedPrefix` are empty, resets to inactive.
   - Otherwise, stays active and resets `candidateWindow` to the new current node's candidates (`selectedIndex = 0`, `firstVisibleIndex = 0`, `pageSize = 9`).
3. **Empty `history`, empty `buffer`:** Resets to inactive.

## InputMethodKit Lifecycle

When `InputMethodKit` calls `InputController.deactivateServer(_:)`, the controller calls `engine?.deactivate()`, hides `candidatesWindow`, and forwards the call to `super.deactivateServer(sender)`.
