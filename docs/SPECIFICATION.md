# Unicorn Input Method Specification

This index and the modules in [`docs/specs/`](specs/) describe Unicorn's architecture and implemented behavior.

## Architecture

Unicorn is a macOS input method written in Swift using a three-tier **Pure Core, Impure Shell** design:

1. **Domain logic (`Engine`):** Deterministic state machine that consumes normalized `KeyCode` values, traverses the symbol trie, maintains undo `history`, and returns ordered `EngineAction` values.
2. **Presentation model (`EngineState`):** Pure methods that derive composition text, cursor selection range, candidate visibility, and candidate lists from state.
3. **Framework shell (`InputController`):** `InputMethodKit` boundary that translates `NSEvent` into `KeyCode`, dispatches to `Engine`, and applies returned actions through `IMKTextInput` and `IMKCandidates`.

Each key event follows the pipeline below. Most events produce one outcome; invalid-input fallback emits `.commit` followed by `.reject`.

```mermaid
flowchart LR
  A["NSEvent"] --> B["KeyCode"] --> C["Engine"] --> D["InputController"]
  D --> E{"EngineAction"}
  E -->|".sync"| F["Update marked text and candidate panel"]
  E -->|".commit"| G["Insert final text and hide panel"]
  E -->|".navigate"| H["Move candidate panel selection"]
  E -->|".reject"| I["Return key event to macOS"]
  G -. "invalid-input fallback" .-> I
```

## Specification Modules

| Module | Scope |
| --- | --- |
| [Activation and Deactivation](specs/activation.md) | Event translation, pass-through, activation, commits, Backspace, and `InputMethodKit` lifecycle |
| [Engine Logic and State Transitions](specs/engine.md) | Normalized inputs, state model, character processing order, paging, history, and runtime bounds |
| [UI Behavior and Presentation](specs/ui.md) | Marked text, candidate-panel synchronization, and navigation callbacks |
| [Security and Distribution](specs/security_and_distribution.md) | Entitlements, signing, `v0.1.2` artifact evidence, installer behavior, and CI/release workflows |
