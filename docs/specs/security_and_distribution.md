# Security and Distribution

For installation instructions and risks, see the [README](../../README.md#building-and-installation).

## Entitlements and Network Behavior

Checked-in [`unicorn/unicorn.entitlements`](../../unicorn/unicorn.entitlements) enables App Sandbox (`com.apple.security.app-sandbox = true`) and grants one temporary exception: `com.apple.security.temporary-exception.mach-register.global-name` for `$(PRODUCT_BUNDLE_IDENTIFIER)_Connection` (the `IMKServer` connection).

- Entitlements do not request network client or server access.
- The Swift code under `unicorn/` and `UnicornCore/` does not implement network communication.

These properties apply to the checked-in source, not automatically to a downloaded binary, and do not remove the inherent keystroke-access risk of an input method.

## Signing and Distribution

### Repository Configuration

[`unicorn.xcodeproj/project.pbxproj`](../../unicorn.xcodeproj/project.pbxproj) sets the macOS deployment target to 15.5 and configures automatic signing with `Apple Development`. The [`Makefile`](../../Makefile) overrides that identity with `-` for an ad-hoc signature. The release workflow builds both `arm64` and `x86_64`; see [Tagged Releases](#tagged-releases).

### Published `v0.1.2` Artifact

The published [`v0.1.2` assets](https://github.com/vic0103520/unicorn-macOS/releases/tag/v0.1.2) have these properties:

- Release assets are `unicorn-macos.zip` (containing `unicorn.app`, `install.sh`, and `checksum.txt`) and standalone `checksum.txt`.
- `unicorn.app/Contents/MacOS/unicorn` is a thin `arm64` Mach-O binary and does not run on Intel Macs.
- `unicorn.app/Contents/Info.plist` declares `LSMinimumSystemVersion = 15.5`.
- `codesign --verify --deep --strict` passes; `codesign -dvvv` reports `Signature=adhoc` and `TeamIdentifier=not set`.
- The executable's SHA-256 digest matches the standalone `checksum.txt` asset. The release notes do not contain the digest.

## Installer Behavior

Release archives include [`install.sh`](../../install.sh). Before modifying the system, the script:

1. Exits with status `1` if `unicorn.app` is not beside `install.sh`.
2. Prints disclosures covering keystroke access, lack of Apple notarization, tampering/corruption warnings, and data exfiltration.
3. Prints the SHA-256 digest of `unicorn.app/Contents/MacOS/unicorn` when present (or prints a warning if missing).
4. Prompts for confirmation (`y` or `yes`, case-insensitive); any other input exits with status `0` and makes no changes.

After confirmation, the script attempts these operations:

1. Remove `com.apple.quarantine` recursively from the bundled `unicorn.app` (`xattr -rd`).
2. Replace `~/Library/Input Methods/unicorn.app`.
3. Register the app with Launch Services (`lsregister -f`).
4. Terminate processes whose command lines match `unicorn.app` (`pkill -f unicorn.app || true`).

The script does not check whether these operations succeeded before printing its success message. See the [installation instructions](../../README.md#install-the-published-archive) for the digest comparison and the check in System Settings.

## Automation

### Pull-Request CI

For pull requests targeting `main`, [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml) runs four jobs on hosted macOS:

1. **`lint`:** Checks the pinned SwiftLint archive against its SHA-256 digest, then installs SwiftLint and runs `make lint`.
2. **`native-tests-and-coverage`:** Runs `make _test` (hostless `UnicornCoreTests` with coverage). Summary rendering and `.xcresult` upload are diagnostic (`continue-on-error: true`) and do not affect job status.
3. **`sanitizer-verification`:** Runs after `native-tests-and-coverage` passes, executing `make _test` with AddressSanitizer and UndefinedBehaviorSanitizer.
4. **`release-cross-architecture`:** Runs `make build CONFIG=Release ARCH=universal`, verifies required bundle files and `Info.plist` metadata against Release build settings, and runs `codesign --verify --deep --strict` asserting `Signature=adhoc` and `TeamIdentifier=not set`.

Pull-request CI does not run `install.sh`, copy the app to `~/Library/Input Methods/`, explicitly register it, activate it, or launch it. Xcode's automatic build-product registration stays within the ephemeral runner. Cross-architecture compilation does not establish runtime compatibility on Intel Macs or older macOS versions.

### Tagged Releases

Tags matching `v*` or `test-*` trigger [`.github/workflows/release.yml`](../../.github/workflows/release.yml) on hosted macOS:

1. **`release` job:** Runs `make build ARCH=universal`. It packages the app, `install.sh`, and a SHA-256 digest of the main executable in `unicorn-macos.zip`. It uploads the archive and the separate `checksum.txt` to a draft release.
2. **`verify` job:** Downloads and extracts the archive, adds `com.apple.quarantine` to the app, and confirms the installer prompt. It fails if `xattr` lists quarantine on the installed copy. It does not check that the installed copy exists, that `xattr` succeeded, or that the executable matches the checksum.
3. For `v*` tags, the workflow publishes the draft if verification succeeds. For `test-*` tags, cleanup runs only if the `verify` job runs. Cleanup attempts to delete the draft release and the remote tag, and ignores errors from both commands.
