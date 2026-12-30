# Unicorn Input Method

Unicorn is a native macOS Unicode input method written in Swift with `InputMethodKit`. It converts Agda-style backslash sequences into Unicode symbols (for example, `\lambda` into `λ`).

## Features and Usage

Type `\` to start a composition. Try `\lambda` and press Enter to insert `λ`. Some sequences insert a symbol immediately. Type `\\` outside a composition to insert a literal `\`.

A visible candidate panel gets keys first. You can select a candidate with Enter, `1` to `9`, or a click. [Panel selection inserts only the chosen candidate](docs/specs/activation.md#final-candidate-selection).

For keys that reach the engine during a composition:

- **Enter:** Inserts the selected symbol or the typed sequence without adding a newline.
- **`1` to `9`:** If the digit cannot extend the sequence, it selects the candidate at that position on the current page. If no candidate is there, the digit passes through to the app.
- **Arrow keys:** Up and Down move by candidate. Left and Right move by page.
- **Backspace:** Undoes the last saved step. When no undo history remains, it deletes raw input or ends the composition.
- **Backslash (`\`):** If it cannot extend the sequence, it keeps the selected symbol in the composition and starts a new sequence. If no candidate is selected, it inserts the composition with a trailing `\`.
- **Other characters:** If a character cannot extend the sequence, Unicorn inserts the best match or the typed sequence, then passes the key to the app. For example, Space can insert a symbol and still type a space.

Outside a composition, keys other than `\` pass through to the app. See [Runtime Bounds](docs/specs/engine.md#runtime-bounds) for sequence, undo, and paging limits.

## Architecture

See the [architecture specification](docs/SPECIFICATION.md#architecture) for the boundary between the engine and the macOS framework.

## Building and Installation

Unicorn targets macOS 15.5. The published `v0.1.2` release contains an `arm64`-only binary and does not run on Intel Macs.

### Install the published archive

1. Download `unicorn-macos.zip` and `checksum.txt` from [GitHub Releases](https://github.com/vic0103520/unicorn-macOS/releases).
2. Extract `unicorn-macos.zip` into a separate directory. Keep the downloaded `checksum.txt` separate from the copy in the archive.
3. From the extracted directory, run this command and compare the SHA-256 digest with the separately downloaded `checksum.txt`. Do not install if they differ.

   ```sh
   shasum -a 256 unicorn.app/Contents/MacOS/unicorn
   ```

   `checksum.txt` covers only the main Unicorn executable, not `install.sh`, the rest of the app bundle, or the archive.

4. Read [Security and Privacy](#security-and-privacy). Run the installer from the extracted directory only if you trust the download and the installer. A matching digest alone does not establish trust.

   ```sh
   sh install.sh
   ```

5. Read the security notice. Confirm only if you accept the risks and want the installer to remove macOS quarantine from the app.
6. Even if the installer reports success, check that Unicorn appears when you [add an input source](#enable-the-input-method).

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
4. Select **Unicorn** from the input menu in the menu bar.

## Security and Privacy

An input method can read keystrokes that apps send to it. This can include private text or passwords in unprotected fields. An untrusted input method could record or send that text.

The `v0.1.2` app and the default source build use ad-hoc signatures. These signatures do not verify the developer's identity. Apple has not notarized the apps. A macOS "damaged" warning can indicate quarantine or a modified download. If macOS blocks the app, leave it blocked unless you trust the download independently of the checksum match.

See [Security and Distribution](docs/specs/security_and_distribution.md) for entitlements, signing, and what the installer changes.

## Technical Documentation

- [Specification](docs/SPECIFICATION.md)
- [Functional Swift style guide](docs/STYLE_GUIDE.md)
- [Documentation guide](docs/DOCUMENTATION_GUIDE.md)
