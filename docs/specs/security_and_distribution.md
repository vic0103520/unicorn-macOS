# Security and Distribution

This document specifies Unicorn's entitlements, signing configuration, published artifact evidence, installer behavior, and CI/release workflows. User-facing risk disclosures are in [Security and Privacy](../../README.md#security-and-privacy).

## Entitlements and Network Behavior

Checked-in [`unicorn/unicorn.entitlements`](../../unicorn/unicorn.entitlements) enables App Sandbox (`com.apple.security.app-sandbox = true`) and grants one temporary exception: `com.apple.security.temporary-exception.mach-register.global-name` for `$(PRODUCT_BUNDLE_IDENTIFIER)_Connection` (the `IMKServer` connection).

- Entitlements do not request network client or server access.
- Checked-in Swift source under `unicorn/` and `UnicornCore/` contains no network APIs.

These properties apply to the checked-in source, not automatically to a downloaded binary, and do not remove the inherent keystroke-access risk of an input method.

## Signing and Distribution

### Repository Configuration

- [`unicorn.xcodeproj/project.pbxproj`](../../unicorn.xcodeproj/project.pbxproj) sets `MACOSX_DEPLOYMENT_TARGET = 15.5`, `CODE_SIGN_STYLE = Automatic`, and `CODE_SIGN_IDENTITY[sdk=macosx*] = "Apple Development"` for the `unicorn` target.
- [`Makefile`](../../Makefile) (`make build`) overrides Xcode signing with `CODE_SIGN_IDENTITY="-"`, `CODE_SIGNING_REQUIRED=YES`, and `CODE_SIGNING_ALLOWED=YES`, producing an ad-hoc signature.
- `make build` targets the host architecture by default (`ARCH=arm64|x86_64|universal`); `make install` and [`.github/workflows/release.yml`](../../.github/workflows/release.yml) pass `ARCH=universal` (`arm64` and `x86_64`).
- Downloaded archives may receive `com.apple.quarantine`. An ad-hoc signature provides neither Apple notarization nor a verified developer identity, so macOS may display security warnings or block execution.

### Published `v0.1.2` Artifact

The latest published GitHub release (`v0.1.2`) was built before universal builds were added to the release workflow. Direct inspection of its assets establishes the following for `v0.1.2` only:

- Release assets are `unicorn-macos.zip` (containing `unicorn.app`, `install.sh`, and `checksum.txt`) and standalone `checksum.txt`.
- `unicorn.app/Contents/MacOS/unicorn` is a thin `arm64` Mach-O binary and does not run on Intel Macs.
- `unicorn.app/Contents/Info.plist` declares `LSMinimumSystemVersion = 15.5`.
- `codesign --verify --deep --strict` passes; `codesign -dvvv` reports `Signature=adhoc` and `TeamIdentifier=not set`.
- The executable's SHA256 digest matches the release's `checksum.txt` asset. (The `v0.1.2` release notes text prints a literal `$(cat dist/checksum.txt)`; use the `checksum.txt` asset.)

Universal release packaging from the current `release.yml` has not yet been verified on a published release.

## Installer Behavior

Release archives include [`install.sh`](../../install.sh). Before modifying the system, the script:

1. Exits with status `1` if `unicorn.app` is not beside `install.sh`.
2. Prints disclosures covering keystroke access, lack of Apple notarization, tampering/corruption warnings, and data exfiltration.
3. Prints the SHA256 digest of `unicorn.app/Contents/MacOS/unicorn` when present (or prints a warning if missing).
4. Prompts for confirmation (`y` or `yes`, case-insensitive); any other input exits with status `0` and makes no changes.

After confirmation, the script attempts these operations:

1. Remove `com.apple.quarantine` recursively from the bundled `unicorn.app` (`xattr -rd`).
2. Replace `~/Library/Input Methods/unicorn.app`.
3. Register the app with Launch Services (`lsregister -f`).
4. Terminate matching `unicorn.app` processes (`pkill -f unicorn.app || true`).

The success message does not confirm installation. To check that Unicorn is available, [look for it in Input Sources](../../README.md#enable-the-input-method).

Printing the digest locally is not independent verification; compare it against `checksum.txt` obtained from the release.

## Automation

### Pull-Request CI

For pull requests targeting `main`, [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml) runs four jobs on hosted macOS:

1. **`lint`:** Installs pinned SwiftLint (SHA256-verified) and runs `make lint`.
2. **`native-tests-and-coverage`:** Runs `make _test` (hostless `UnicornCoreTests` with coverage). Summary rendering and `.xcresult` upload are diagnostic (`continue-on-error: true`) and do not affect job status.
3. **`sanitizer-verification`:** Runs after `native-tests-and-coverage` passes, executing `make _test` with AddressSanitizer and UndefinedBehaviorSanitizer.
4. **`release-cross-architecture`:** Runs `make build CONFIG=Release ARCH=universal`, verifies required bundle files and `Info.plist` metadata against Release build settings, and runs `codesign --verify --deep --strict` asserting `Signature=adhoc` and `TeamIdentifier=not set`.

Pull-request CI does not run `install.sh`, copy the app to `~/Library/Input Methods/`, explicitly register it, activate it, or launch it. Xcode's automatic build-product registration stays within the ephemeral runner. Cross-architecture compilation does not establish runtime compatibility on Intel Macs or older macOS versions.

### Tagged Releases

Tags matching `v*` or `test-*` trigger [`.github/workflows/release.yml`](../../.github/workflows/release.yml) on hosted macOS:

1. **`release` job:** Runs `make build ARCH=universal`, copies `unicorn.app` and `install.sh` to `dist/`, writes the executable SHA256 to `dist/checksum.txt`, zips `dist/` into `unicorn-macos.zip`, and uploads `unicorn-macos.zip` and `checksum.txt` to a draft GitHub release.
2. **`verify` job:** Downloads `unicorn-macos.zip`, adds `com.apple.quarantine` to `unicorn.app`, and runs `install.sh` with `y`. The check fails if the `xattr` output for `~/Library/Input Methods/unicorn.app` lists `com.apple.quarantine`. It does not confirm that the app exists or that `xattr` succeeded.
3. For `v*` tags, publishes the draft if the preceding steps succeed. For `test-*` tags, the `always()` cleanup step runs only if the `verify` job runs. It attempts to delete the draft release and the remote tag, and ignores errors from both commands.

The `verify` job extracts the bundled `checksum.txt`. It does not download the standalone asset or compare the executable's digest with either copy.
