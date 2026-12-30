# UI Behavior and Presentation

Pure methods on `EngineState` compute display values without calling macOS APIs. `InputController` applies those values to `IMKTextInput` and the global `IMKCandidates` panel initialized by `AppDelegate`. For each `.sync` action, it uses the state after the engine processes the entire event.

## Marked Text

- `EngineState.compositionText()` returns `committedPrefix + buffer`.
- `EngineState.selectionRange()` returns `NSRange(location: compositionText().count, length: 0)`. It uses the Swift character count without converting it to the UTF-16 offset that Cocoa expects.
- On `.sync`, `InputController` calls `IMKTextInput.setMarkedText(_:selectionRange:replacementRange:)` with `compositionText()`, `selectionRange()`, and `NSRange(location: NSNotFound, length: NSNotFound)`. No attributed-string styling (underline, color, etc.) is applied; visual rendering is left to the host application and `InputMethodKit`.
- On `.commit(text)`, `InputController` calls `IMKTextInput.insertText(_:replacementRange:)` with `NSRange(location: NSNotFound, length: NSNotFound)` and hides the candidate panel.

## Candidate Panel

- `AppDelegate` creates `IMKServer` (`<bundleID>_Connection`) and a single-column scrolling `IMKCandidates` panel (`kIMKSingleColumnScrollingCandidatePanel`).
- `EngineState.shouldShowCandidates()` returns `true` only when `active` is `true` and `candidateWindow.candidates` is nonempty.
- On `.sync`, `InputController` calls `candidatesWindow?.update()` followed by `candidatesWindow?.show()` when `shouldShowCandidates()` is `true`; otherwise it calls `candidatesWindow?.hide()`.
- `InputController.candidates(_:)` returns `engine?.state.candidates() ?? []`, exposing the full candidate list for the current trie node.
- `CandidateWindow` tracks `selectedIndex`, `firstVisibleIndex`, and `pageSize` (9) for engine navigation and `1`–`9` selection. These values do not constrain how many rows `IMKCandidates` renders on screen.

## Navigation and Selection

- `.navigate(.up)` and `.navigate(.down)` call `candidatesWindow?.moveUp(nil)` and `candidatesWindow?.moveDown(nil)`.
- `.navigate(.pageUp)` and `.navigate(.pageDown)` call `candidatesWindow?.moveLeft(nil)` and `candidatesWindow?.moveRight(nil)` (`InputMethodKit` maps left and right movement to page navigation in vertical panels).
- When a navigation key reaches the engine, the engine and panel move their selections independently. Navigation does not emit `.sync` or send `selectedIndex` to `IMKCandidates`.
- The panel uses the `candidateSelected(_:)` callback for [final candidate selection](activation.md#final-candidate-selection), including selection with Enter.
- Processing priority, paging formulas, and `1`–`9` selection rules are defined in [Engine Logic and State Transitions](engine.md).
