# Building

MacroSIP builds with SwiftPM and the Xcode Command Line Tools from pinned OpenSSL, Opus, and PJSIP source tarballs.

## Requirements

- macOS 14+ on an **Apple Silicon (`arm64`)** Mac: `scripts/build-pjsip.sh` compiles `arm64` natively, cross-compiles `x86_64`, and merges universal archives with `lipo`.
- Xcode Command Line Tools (`xcode-select --install`). Startup checks verify `clang`, `make`, `curl`, `perl`, `lipo`, `otool`, `shasum`, and `patch`.
- Network access on the first run to download source tarballs into `third_party/downloads/`.
- Rosetta 2 (`softwareupdate --install-rosetta --agree-to-license`) to run `x86_64` slice tests locally.

## Step 1: Build PJSIP and dependencies (`scripts/build-pjsip.sh`)

```sh
scripts/build-pjsip.sh                  # first run ~5 min; cached reruns finish in seconds
scripts/build-pjsip.sh --clean          # clear build outputs while keeping downloaded tarballs
JOBS=4 KEEP_BUILD=1 scripts/build-pjsip.sh
```

The script verifies each tarball's SHA-256 checksum and compiles both architectures (`arm64` and `--host=x86_64-apple-darwin`) with `-mmacosx-version-min=14.0`:

| Component | Version | Configuration |
|---|---|---|
| OpenSSL | 3.5.9 (LTS) | Static `libssl.a` and `libcrypto.a` (`no-shared no-module no-tests`, `build_libs` and `install_dev` targets). |
| Opus | 1.6.1 | Static `libopus.a` (`--disable-shared --enable-static --disable-doc --disable-extra-programs`). |
| pjproject | 2.17 | Applies `scripts/pjsip-patches/0001-ipv6-ice-bind-any.patch` (replaces IPv6 ICE bind address `"0"` with `"::"`) and `third_party/pjsip/config_site.h`: `PJ_HAS_IPV6=1`, `PJSUA_MAX_CALLS=8`, `PJSUA_MAX_ACC=8`, TLS via OpenSSL (`--disable-darwin-ssl`), SRTP (SDES), WebRTC AEC, audio-only (`--disable-video`), and G.711, G.722, G.722.1, GSM, iLBC, Speex, and Opus codecs. |

After compilation, `lipo` merges the archives into `third_party/deps/universal/lib/` and `third_party/pjsip/lib/` (stripping host-triple suffixes from `.a` filenames) plus `third_party/pjsip/bin/pjsua`, and wraps architecture-dependent headers (`m_auto.h`, `os_auto.h`) in `#if defined(__aarch64__)` / `#elif defined(__x86_64__)`. The script checks the `configure` log, each archive's `minos`, and `pjsua` linkage against system libraries only. Build stamps hash versions, flags, patches, and `config_site.h`, so editing `config_site.h` rebuilds only PJSIP.

## Step 2: Build Swift targets (`swift build`)

```sh
swift build                                        # debug, native architecture
swift build --arch arm64 --arch x86_64 -c release  # universal release build
.build/debug/pjsip-smoke                           # prints PJSIP version, codecs, and audio devices
```

`Package.swift` links the 18 PJSIP archives in `pjsipLibraries` (kept in sync with `third_party/pjsip/LINKFLAGS`), `libopus.a`, `libssl.a`, `libcrypto.a`, and `-lc++` (for `libwebrtc`), passes header paths via `-Xcc -I`, and sets the `@executable_path/../Frameworks` `rpath` for `Sparkle 2.7.3`. Universal builds write products to `.build/out/Products/<Config>` (query the exact path with `--show-bin-path`). Because SwiftPM does not track changes inside prebuilt `.a` archives, run `rm -rf .build` after rebuilding PJSIP.

## Step 3: Package `MacroSIP.app` and DMG

```sh
scripts/make-app.sh                # release: universal dist/MacroSIP.app
scripts/make-app.sh debug          # debug: native slice with --mock-engine and --demo-state enabled
ARCHS=arm64 scripts/make-app.sh    # single-architecture release
scripts/make-dmg.sh                # builds dist/MacroSIP-<version>.dmg and prints its SHA-256
```

`make-app.sh` builds `MacroSIPApp`, checks architecture slices, copies `Sparkle.framework`, `{en,ru}.lproj`, `InfoPlist.strings`, and `packaging/AppIcon.icns` (regenerated from `packaging/AppIcon.svg` via `swift scripts/make-icon.swift`), generates `Info.plist` (`com.hsmm.macrosip`, `sip`/`sips`/`tel` URL schemes, Sparkle keys, version from the nearest git tag, build number from commit count), strips extra `rpath` entries, and ad-hoc signs nested binaries inside-out with Hardened Runtime and `packaging/Entitlements.plist`. `--log-level 0–6` (`MACROSIP_LOG_LEVEL`) works in all builds; demo flags are active only in `debug` builds ([[Testing]]).

## Universal build

One universal `MacroSIP.app` bundle and one DMG run natively on Apple Silicon and Intel Macs by linking PJSIP, OpenSSL, and Opus statically. Verify the `x86_64` slice locally with `SELFTEST_ARCH=x86_64 scripts/selftest-call.sh` under Rosetta 2; CI also builds and tests natively on an Intel runner.

| Symptom | Cause and fix |
|---|---|
| `Apple Silicon (arm64) host required` | `build-pjsip.sh` cross-compiles `x86_64` on `arm64`. On Intel, download the `pjsip-universal` artifact from GitHub Actions. |
| `SHA-256 mismatch for ...` | Corrupt archive in `third_party/downloads/`: delete the file and rerun `scripts/build-pjsip.sh`. |
| `plugin for module SwiftUIMacros not found` | `@State` requires Xcode's macro plugin under Command Line Tools; use `@Local` from `Views/Components/Local.swift`. |
| `swift test` fails to find `Testing` or its macros | Run tests via `scripts/test.sh` (passes the macro plugin and `Testing.framework` paths). |
| PJSIP changes do not take effect after rebuild | Clear the SwiftPM build cache: `rm -rf .build`. |
| `Sparkle.framework not found` in `make-app.sh` | Run `swift package resolve` or `swift build` first. |
| `PJSUA_INVALID_ID` fails to compile in Swift | Imported as a C enum case; use `PJSUA_INVALID_ID.rawValue`. |

See also [[Architecture]], [[Installation]], and [[Troubleshooting]].

Other pages: [[Home]] · [[Главная]] (Русский)
