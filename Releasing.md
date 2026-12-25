# Releasing

Pushing a version tag to `main` triggers `.github/workflows/release.yml`, which builds the universal DMG, creates a GitHub Release, signs and updates the Sparkle feed, and refreshes the Homebrew cask.

## Version numbers

MacroSIP uses `YY.MINOR.PATCH`: `YY` is the two-digit release-line year (`26` for 2026; 2027 releases start at `27.0.0`), `MINOR` increments for features, and `PATCH` for fixes. Release candidates append `-rc.N`; tag names must match `^[0-9]+\.[0-9]+\.[0-9]+(-rc\.[0-9]+)?$`.

| Field | Source | Role |
|---|---|---|
| `CFBundleShortVersionString` | `make-app.sh`: `git describe --tags --abbrev=0` | Display version in About; verified against the git tag during DMG packaging. |
| `CFBundleVersion` | `make-app.sh`: `git rev-list --count HEAD` | Build number used by Sparkle to order updates. |
| `Product.version` / `Product.fallbackVersion` | `Sources/MacroSIPCore/Product.swift` | `Product.version` reads `CFBundleShortVersionString` at runtime; `fallbackVersion` (`"26.4.3"`) applies outside an app bundle and is bumped manually before a final release. |

Tag every release on a later commit than the previous tag (including a final release after `-rc.N`): if `CFBundleVersion` matches an existing entry in the feed, `scripts/make-appcast.sh --check` halts the workflow before creating the release.

## Release checklist

1. Run `swift build`, `scripts/test.sh`, `scripts/selftest-call.sh`, `scripts/check-strings.sh`, and `scripts/make-dmg.sh` locally, then mount the DMG and launch the app.
2. For a final release, update `Product.fallbackVersion` in `Sources/MacroSIPCore/Product.swift` and `docs/ROADMAP.md`, then commit to `main`.
3. Tag and push:

   ```sh
   git tag 26.4.3-rc.1 && git push origin 26.4.3-rc.1   # release candidate
   git tag 26.4.3 && git push origin 26.4.3             # final release on a later commit
   ```

4. Wait for `release.yml` to finish, then verify `appcast.xml`, in-app updating from an earlier build, and `brew install --cask hsmm/tap/macrosip`.

## GitHub Actions pipeline

`release.yml` runs in `HSMM/MacroSIP` without a shared `concurrency` group so concurrent tags queue instead of cancelling one another:

- **`dmg` (`macos-15`, `arm64`)** — validates the tag format and the `SPARKLE_PRIVATE_KEY` repository secret, runs the build, `scripts/test.sh`, and `scripts/selftest-call.sh` (natively and under Rosetta 2), packages the universal `dist/MacroSIP-<tag>.dmg`, and verifies `CFBundleShortVersionString` against the tag. Next, `scripts/publish-appcast.sh --check` confirms `CFBundleVersion` uniqueness in `gh-pages`, `gh release create` publishes the release (`--prerelease` for `-rc.N`, `--clobber` on reruns), and `publish-appcast.sh` renders the release notes to HTML and invokes `scripts/make-appcast.sh`. The generated `appcast.xml` is attached to the release and pushed to `gh-pages` (up to 5 attempts with a fresh `fetch` on concurrent pushes).
- **`homebrew` (`ubuntu-latest`)** — runs after `dmg` when the `TAP_TOKEN` repository secret (a fine-grained PAT granting `Contents` write access to `HSMM/homebrew-tap`) is configured. Downloads the DMG artifact and runs `scripts/update-cask.sh` to update the version and SHA-256 in `Casks/macrosip.rb` from `packaging/homebrew/macrosip.rb`. Skipped when `TAP_TOKEN` is unset.

## Update feed

The app checks `https://raw.githubusercontent.com/HSMM/MacroSIP/gh-pages/appcast.xml` (`SUFeedURL`) shortly after launch and every 24 hours. `generate_appcast` signs each feed item with the EdDSA (ed25519) key from `SPARKLE_PRIVATE_KEY`, and clients verify the DMG against `SUPublicEDKey` in `Info.plist`. `-rc.N` builds publish to the `beta` channel (`--channel beta`), visible when pre-release updates are enabled (on by default in `-rc` builds).

App bundles are ad-hoc signed inside-out with Hardened Runtime (`codesign --options runtime`) from Sparkle's XPC services and `Sparkle.framework` out to the app with `packaging/Entitlements.plist` (`audio-input`, `addressbook`, and `com.apple.security.cs.disable-library-validation` so the embedded framework loads without a Team ID; remove `disable-library-validation` once signing with a Developer ID). Users confirm Gatekeeper once on the initial manual DMG install, Sparkle updates are trusted through their EdDSA signature, and macOS prompts for microphone access again after updating an ad-hoc build ([[Installation]]).

The public documentation site (`https://hsmm.github.io/MacroSIP/wiki/`) is built from a wiki clone with `scripts/build-wiki-site.py <wiki-clone> <output-dir>`.

See also [[Building]], [[Testing]], [[Installation]].

Other pages: [[Home]] · [[Главная]] (Русский)
