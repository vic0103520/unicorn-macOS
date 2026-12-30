# Engine Logic and State Transitions

`Engine.processKey(keyCode:)` applies the [activation guard](activation.md#activation), then calls the pure function `reduce(state:keyCode:)`. It stores the next state and returns an ordered list of actions.

## Inputs, Actions, and Trie

- **`KeyCode`:** `.up` (126), `.down` (125), `.left` (123), `.right` (124), `.backspace` (51), `.enter` (Return 36 or keypad Enter 76), or `.chars(String)`. See [Event Translation and Pass-through](activation.md#event-translation-and-pass-through) for event filters.
- **`EngineAction`:** `.sync`, `.navigate(CandidateNavigation)`, `.commit(String)`, or `.reject`. See [UI Behavior and Presentation](ui.md) and [Event Translation and Pass-through](activation.md#event-translation-and-pass-through) for how the controller applies them.
- **`Trie`:** Immutable lookup tree decoded from [`unicorn/keymap.json`](../../unicorn/keymap.json). A node can have a `">>"` entry with an array of candidate strings. Each single-character key identifies a child node. The decoder ignores other keys.

## State

`EngineState` holds the composition state:

- **`path`:** The root and the trie nodes reached so far.
- **`buffer`:** Raw text for the current segment, normally starting with a backslash.
- **`committedPrefix`:** Symbols saved by soft commits but not yet inserted in the app.
- **`active`:** Whether a composition is in progress.
- **`candidateWindow`:** Current candidates, selected index, first visible index, and page size.
- **`history`:** State snapshots for Backspace. The engine clears the history inside each snapshot to prevent recursive growth.

A terminal commit or `deactivate()` restores the inactive state: `active` is `false`, `path` contains only the root, and `buffer`, `committedPrefix`, `candidateWindow`, and `history` are empty.

## Processing Order

### Navigation and Controls

- **Up / Down:** Move the selected index by one, stopping at either end of the list. Shift `firstVisibleIndex` if necessary to keep the selected index in the current page. Return `[.navigate(.up)]` or `[.navigate(.down)]`.
- **Left / Page Up:** Subtract `pageSize` from `firstVisibleIndex`, with a minimum of `0`. Keep the previous selection's offset from the page start, except when the previous `selectedIndex` is less than `pageSize` and the new page starts at `0`: select index `0` instead. Clamp the selected index to the list and return `[.navigate(.pageUp)]`.
- **Right / Page Down:** Add `pageSize` to `firstVisibleIndex` and select the candidate at the new start. If that start would be outside the list, select the last candidate and set `firstVisibleIndex` to `max(0, count - pageSize)`. Return `[.navigate(.pageDown)]`.

On an empty list, Up and Down leave the indices unchanged, and Left and Right set `selectedIndex` to `-1`. No navigation action saves a history snapshot. See [Activation and Deactivation](activation.md) for Enter and Backspace.

### Character Payloads

The reducer processes `.chars` one Swift `Character` at a time. It passes the new state to the next step and appends each step's actions in order. If a step deactivates the engine, only a backslash can reactivate it within that payload. Any other remaining character adds `.reject` without changing the inactive state.

For each character while active, the first matching rule applies:

1. **Trie continuation:** Follow a matching child if the buffer is below its [limit](#runtime-bounds). A leaf with exactly one candidate commits `committedPrefix + candidate`. Otherwise, append the child to `path` and the character to `buffer`, load the child's candidates with both indices set to `0`, save the prior state, and return `[.sync]`.
2. **Backslash:** Apply [Backslash Handling](#backslash-handling).
3. **ASCII digit `1` to `9`:** Apply [Numeric Selection](#numeric-selection).
4. **Any remaining character:** Apply [Invalid-Input Fallback](#invalid-input-fallback).

### Backslash Handling

If the current trie step cannot continue with a backslash:

- **With a selected candidate:** Save the prior state and append the candidate to `committedPrefix`. Reset `path` to the root, empty `candidateWindow`, and set `buffer` to one backslash. Stay active and return `[.sync]`. This is a soft commit.
- **Without a selected candidate:** Commit `committedPrefix + buffer + "\\"`. The backslash is part of the committed text.

In the bundled keymap, the root has a backslash child that is a leaf with one literal backslash candidate. After activation, a second backslash from that root takes the trie continuation branch instead of these rules.

### Numeric Selection

When trie continuation fails for an ASCII digit `d` from `1` to `9`, the engine looks up the candidate at `firstVisibleIndex + d - 1`. If found, it commits `committedPrefix + candidate`. If not, it returns `[.reject]` without changing the state.

### Invalid-Input Fallback

Choose the selected candidate, the first candidate, or `buffer`, in that order. Prefix it with `committedPrefix`, reset the state, and return `.commit(text)` followed by `.reject`.

## Runtime Bounds

- **Raw segment:** The trie can extend `buffer` to at most 50 Swift characters, including its leading backslash. Once the buffer reaches the limit, the next character goes to the backslash, digit, or invalid-input rule. The limit does not apply to the accumulated `committedPrefix`.
- **Undo history:** The engine saves snapshots on activation, nonterminal trie steps, and soft commits. Retaining a snapshot beyond the 100-entry limit discards the oldest one.
- **Candidate page:** The engine uses nine candidates per page. This does not limit the total candidate list.
