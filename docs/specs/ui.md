# UI Behavior and Presentation

`InputController` handles each `.sync` action using the state after the engine processes the entire event, not the state at the step that produced the action.

## Marked Text

- `EngineState.compositionText()` returns `committedPrefix + buffer`.
- `EngineState.selectionRange()` returns `NSRange(location: compositionText().count, length: 0)`. It uses the Swift character count without converting it to the UTF-16 offset that Cocoa expects.
- On `.sync`, `InputController` calls `IMKTextInput.setMarkedText(_:selectionRange:replacementRange:)` with `compositionText()`, `selectionRange()`, and `NSRange(location: NSNotFound, length: NSNotFound)`. No attributed-string styling (underline, color, etc.) is applied; visual rendering is left to the host application and `InputMethodKit`.
- On `.commit(text)`, `InputController` calls `IMKTextInput.insertText(_:replacementRange:)` with `NSRange(location: NSNotFound, length: NSNotFound)` and hides the candidate panel.

## Candidate Panel

`AppDelegate` creates a single-column scrolling `IMKCandidates` panel. InputMethodKit sets the panel's layout; the [engine page size](engine.md#runtime-bounds) does not control it.

On `.sync`, the controller updates and shows the panel if the engine is active and has candidates. Otherwise, it hides the panel. The `candidates(_:)` callback returns the full current candidate list, not just the engine's current page.

## Navigation and Selection

- `.navigate(.up)` and `.navigate(.down)` call `candidatesWindow?.moveUp(nil)` and `candidatesWindow?.moveDown(nil)`.
- `.navigate(.pageUp)` and `.navigate(.pageDown)` call `candidatesWindow?.moveLeft(nil)` and `candidatesWindow?.moveRight(nil)`.
- The controller does not send the engine's `selectedIndex` to the panel. It also does not update the engine when only the panel selection changes. See [Final Candidate Selection](activation.md#final-candidate-selection) for how the controller commits a panel selection.
