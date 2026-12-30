# Unicorn Input Method

Unicorn is a native macOS Unicode input method written in Swift with `InputMethodKit`. It converts Agda-style backslash sequences into Unicode symbols (for example, `\lambda` into `λ`).

## Features and Usage

A visible candidate panel gets keys first. It can use Enter or `1`–`9` to insert just the chosen candidate. These rules apply to keys that reach the engine:

- **Start a composition:** Type `\` while inactive. The sequence appears as marked text. Some sequences insert a symbol immediately. The panel opens when candidates remain available for selection. Outside a composition, other keys pass through to macOS.
- **Enter:** If a candidate is selected or raw input remains, commits the composition without inserting a newline. Otherwise, Enter passes through without committing.
- **1–9:** If the digit cannot continue the sequence, it commits the candidate at that position on the current nine-item page. If no candidate is there, the digit passes through and the composition stays active.
- **Up / Down:** Moves candidate selection by one item.
- **Left / Right:** Moves by candidate page.
- **Backspace:** Restores the most recent available snapshot. Unicorn keeps up to 100 snapshots. When none remain, Backspace deletes the last character of the current raw input. If that input is already empty, Backspace exits even if the composition still contains symbols.
- **Backslash (`\`):** When `\` cannot continue the sequence and a candidate is selected, keeps that symbol in the composition and starts a new `\` sequence. With the bundled keymap, `\\` from inactive inserts a literal `\` and exits.
- **Other characters:** If a character cannot extend an active sequence and does not invoke a special handler, Unicorn commits the composition using the selected candidate, first candidate, or typed sequence, in that order. It then passes the key to macOS.

See [the behavior specifications](docs/SPECIFICATION.md) for exact state transitions and edge cases.

## Architecture

Unicorn separates pure core logic from macOS framework code in three layers: `Engine` (deterministic state transitions and trie lookup), `EngineState` (derived composition and candidate presentation values), and `InputController` (`InputMethodKit` event and UI handling). See [Architecture](docs/SPECIFICATION.md#architecture) for the full definition.

## Building and Installation

Unicorn targets macOS 15.5. The published `v0.1.2` release contains an `arm64`-only binary and does not run on Intel Macs.

### Install the published archive

1. Download `unicorn-macos.zip` and `checksum.txt` from [GitHub Releases](https://github.com/vic0103520/unicorn-macOS/releases).
2. Extract `unicorn-macos.zip` into a directory (the archive also contains a `checksum.txt`, so keep the release asset separately when comparing).
3. From the extracted directory, verify that the SHA256 digest matches the release `checksum.txt`:

   ```sh
   shasum -a 256 unicorn.app/Contents/MacOS/unicorn
   ```

   `checksum.txt` covers only the main Unicorn executable, not `install.sh`, the rest of the app bundle, or the archive.

4. Run the installer from the extracted directory only if you trust both the release source and the installer:

   ```sh
   sh install.sh
   ```

5. Read the security notice and confirm only if you accept the risks.
6. Check that Unicorn appears when you [add an input source](#enable-the-input-method). The installer message does not confirm installation.

### Build and install from source

Build a universal Release app and install it into `~/Library/Input Methods/unicorn.app`:

```sh
make install
```

See [`Makefile`](Makefile) for build targets and options, and [`AGENTS.md`](AGENTS.md) for contributor commands.

### Enable the input method

1. Open **System Settings** > **Keyboard**.
2. Under **Text Input**, click **Edit**, then click **+**.
3. Search for **Unicorn** and click **Add**.

## Security and Privacy

Builds produced by [`Makefile`](Makefile) and the published `v0.1.2` archive are ad-hoc signed and not notarized by Apple, so macOS may display security warnings or block execution. Consider these risks before installing:

1. **Full keystroke access:** An input method can observe every keystroke across applications, including passwords and private data.
2. **No Apple notarization:** Apple has not scanned the binary for malware, and an ad-hoc signature does not verify the developer's identity.
3. **Tampering risk:** A macOS "damaged" warning can indicate quarantine or a modified download.
4. **Data exfiltration risk:** Any untrusted input method could transmit captured input.

The source is available in this [GitHub repository](https://github.com/vic0103520/unicorn-macOS). Checked-in entitlements do not request network access, and the current Swift source contains no network code.

`install.sh` displays the binary's SHA256 digest and asks for confirmation. If you confirm, it attempts to remove `com.apple.quarantine`, copy `unicorn.app` to `~/Library/Input Methods/`, and register it with Launch Services. Printing the digest locally does not verify integrity on its own; compare it against `checksum.txt` downloaded from the release page. If macOS still blocks the app, leave it blocked unless you trust the download independently of the checksum match.

See [Security and Distribution](docs/specs/security_and_distribution.md) for signing, installer, integrity, and release details.

## Technical Documentation

- [Specification](docs/SPECIFICATION.md)
- [Functional Swift style guide](docs/STYLE_GUIDE.md)
- [Documentation guide](docs/DOCUMENTATION_GUIDE.md)
