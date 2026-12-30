# Activation and Deactivation

## Event Translation and Pass-through

`InputMethodKit` sends key events to a visible candidate panel first. It sends unhandled events to the controller.

`InputController.handle(_:client:)` handles events in this order:

1. Returns `false` if the event is `nil`, the engine fails to load from `keymap.json`, or translation fails. `KeyCode(event:)` rejects events other than `keyDown`, events with Command or Control, and non-special keys without `event.characters`. Shift and Option do not prevent translation.
2. Calls `Engine.processKey(keyCode:)` and returns `false` if the action list is empty.
3. If the list is nonempty but `sender` does not conform to `IMKTextInput`, returns `true` without applying any actions.
4. With an `IMKTextInput` client, applies all actions in order. If any action is `.reject`, returns `false` for the entire event, even if an action has already inserted text. Otherwise returns `true`.

## Activation

While inactive, the engine starts a composition only on `.chars("\\")`. It puts the backslash in `buffer` without advancing the trie, saves the prior inactive state, and returns `[.sync]`. Other inputs leave the state unchanged and return `[]`.

## Commit and Deactivation

A terminal commit returns `.commit(text)` and restores the [inactive state](engine.md#state). See [Character Payloads](engine.md#character-payloads) for the rules that can commit during character processing.

### Enter

When Enter reaches the active engine, it commits `committedPrefix + selectedCandidate`, or `committedPrefix + buffer` if no candidate is selected. Neither commit inserts a newline. If there is no selected candidate and `buffer` is empty, Enter returns `[.reject]` without changing the state.

### Final Candidate Selection

If the panel handles Enter, a digit selection, or a click, `InputMethodKit` calls `InputController.candidateSelected(_:)`. If a client is available, the controller inserts only the candidate string, hides the panel, and deactivates the engine. This discards any `committedPrefix` kept in the composition.

### Escape

`KeyCode` has no Escape case. An Escape `keyDown` without Command or Control becomes `.chars` only if `event.characters` is not `nil`. It then follows the [character processing rules](engine.md#character-payloads).

## Backspace

During a composition, Backspace applies the first matching rule and returns `[.sync]`:

1. **Nonempty `history`:** Restores the latest snapshot and removes it from `history`. Restoring the pre-activation snapshot deactivates the composition.
2. **Empty `history`, nonempty `buffer`:** Removes the last character from `buffer` and, when `path.count > 1`, removes the last node from `path`.
   - If both the resulting `buffer` and `committedPrefix` are empty, resets to inactive.
   - Otherwise, stays active, loads candidates from the new current node, and resets both candidate indices to `0`.
3. **Empty `history`, empty `buffer`:** Resets to inactive.

## InputMethodKit Lifecycle

When `InputMethodKit` calls `InputController.deactivateServer(_:)`, the controller resets the engine, hides the panel, and calls the superclass implementation.
