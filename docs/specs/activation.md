# Activation and Deactivation

## Event Translation and Pass-through

`InputController.handle(_:client:)` translates each `NSEvent` into a `KeyCode`, dispatches it to `Engine.processKey(keyCode:)`, and executes the returned `EngineAction` list in order.

- **Not consumed (`false`):**
  - `engine` failed to load `keymap.json` from the bundle.
  - `KeyCode(event:)` returns `nil`: non-`keyDown` events, events with Command or Control modifiers, or non-special keys whose `event.characters` is `nil`. (Shift and Option are allowed through.)
  - `Engine` is inactive and receives any `KeyCode` other than `.chars("\\")`: `processKey` returns `[]` with no state change.
  - The returned action list contains `.reject`. All actions in the list still run in order (for example, `.commit` followed by `.reject` inserts resolved text before returning the original event to macOS).
- **Consumed (`true`):**
  - Non-empty actions containing no `.reject`.
  - If `sender` does not conform to `IMKTextInput` after `processKey` returns non-empty actions, the controller consumes the event without issuing UI updates.

## Activation

When `Engine` is inactive and receives `.chars("\\")`:

- `active` becomes `true`, `buffer` becomes `"\\"`, `committedPrefix` is `""`, `path` is `[root]`, and `candidateWindow` is empty.
- The prior inactive state is pushed to `history`.
- `Engine` returns `[.sync]`, updating marked text and the candidate panel.

## Commit and Deactivation

A terminal engine commit resets state to inactive (`active = false`, `buffer = ""`, `committedPrefix = ""`, `path = [root]`, `candidateWindow = .empty()`, `history = []`) and returns `.commit(text)`.

### Enter

- **Active, candidate selected:** Terminal commit of `committedPrefix + selectedCandidate`. Enter is consumed and no newline is inserted.
- **Active, no candidate selected, nonempty `buffer`:** Terminal commit of `committedPrefix + buffer`. Enter is consumed and no newline is inserted.
- **Active, no candidate selected, empty `buffer`:** Returns `[.reject]` without resetting state.
- **Inactive:** `processKey` returns `[]` (not consumed). Calling `reduce` directly on an inactive empty state returns `[.reject]`.

### Automatic and Numeric Commits

Character processing determines whether an input commits, stays active, or falls back (see [Processing Order](engine.md#processing-order)):

- **Deactivates via terminal commit:** Single-candidate trie leaf, backslash when no candidate is selected, in-range `1`–`9` selection, and invalid-input fallback (which emits `.commit` then `.reject`).
- **Remains active:** Non-leaf or multi-candidate trie step, soft commit (backslash with a selected candidate), and out-of-range `1`–`9` selection (`.reject`).
- **Double backslash (`\\`):** In the bundled [`keymap.json`](../../unicorn/keymap.json), `\` is a root child with a single candidate (`"\\"`). Typing `\\` from inactive therefore hits the single-candidate leaf rule and commits `"\\"`. Without that keymap entry, the second `\` hits the no-candidate backslash fallback and commits `"\\\\"`.

### Mouse Selection

When `InputMethodKit` invokes `InputController.candidateSelected(_:)`, the controller inserts `candidateString.string` directly, hides the candidate panel, and calls `engine?.deactivate()`. This callback bypasses `Engine`'s terminal-commit path and does not prepend `committedPrefix`.

### Escape

`KeyCode` has no Escape case. An Escape key event enters `.chars` with its translated characters and follows the character processing rules in [Engine Logic and State Transitions](engine.md#character-payloads).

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
