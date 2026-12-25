# Testing

MacroSIP is verified across three layers: Swift Testing unit and integration suites for `MacroSIPCore`, an end-to-end SIP call against independent `pjsua` processes, and UI scenarios driven over `MockEngine`.

## Unit and engine tests (`scripts/test.sh`)

```sh
scripts/test.sh                           # run all test suites
scripts/test.sh --filter DialStringTests  # forward extra flags to swift test
```

Always run tests via `scripts/test.sh`: it passes the `Testing` macro plugin path to SwiftPM and, on Command Line Tools 26.4 / Swift 6.3, probes and adds search and `rpath` flags for `Testing.framework` and its interop library when needed.

`Tests/MacroSIPCoreTests/` contains **32 files and ~415 `@Test` cases**:

- **Models, storage, and media** — dial-string parsing (`sip:`, `tel:`, phone numbers), contact normalization and matching, quick keys, atomic `JSONStore` writes and corrupt-JSON recovery, backward-compatible `settings.json` and call-log decoding, MicroSIP import, Keychain access, WAV-to-M4A transcoding, and stereo channel splitting.
- **Engine, protocols, and networking** — `Engine` and account lifecycle, loopback calls (null audio, `monitorNetwork: false`), hold, DTMF, transfer, conference, recording, SIP `MESSAGE`, MOS calculation, Opus FEC/DTX, output-only `ToneOutput`, auto-answer and incoming deny rules, RFC 3326 `Reason: SIP;cause=200`, dual-stack IPv6 and STUN bypass, TLS 1.3, and exponential backoff reconnects plus `re-INVITE` against in-process UDP and DNS stubs.
- **Directory and hardware** — CSV/JSON feed parsing, concurrent `DirectoryService` fan-out and deadlines, LDAP queries against a local `NWListener` server, Google OAuth PKCE and People API, and USB HID filtering and deduplication in `HeadsetButtons`.

## End-to-end call (`scripts/selftest-call.sh`)

```sh
scripts/selftest-call.sh                          # native architecture
SELFTEST_ARCH=x86_64 scripts/selftest-call.sh     # test the x86_64 slice under Rosetta 2
SELFTEST_LOG=/tmp/selftest.log SELFTEST_LOG_LEVEL=5 scripts/selftest-call.sh
```

The script spawns two local `third_party/pjsip/bin/pjsua` endpoints on ports 5080 and 5081 (null audio, auto-answer, 600 Hz tone, telnet consoles on 5088 and 5089 driven via `/usr/bin/nc` or `SELFTEST_NC`) and runs `macrosip-cli --selftest` (or a prebuilt binary from `SELFTEST_CLI`). Against the real PJSIP stack it verifies two-way RTP, hold/resume, DTMF (RFC 2833 and SIP `INFO`), mono and stereo M4A recording, `SUBSCRIBE`/`NOTIFY` presence, conference merge and split, incoming call handling and deny rules, blind and attended transfers, digest registration against the built-in `SIPStub` (including authorized `INVITE` packets above 1300 bytes), mid-call network changes, quality scoring, and a GSM-only call.

## Demo modes, UI self-tests, and snapshots

Debug app builds (`scripts/make-app.sh debug`) accept launch flags from `Sources/MacroSIPApp/Model/LaunchOptions.swift`:

| Flag | Effect |
|---|---|
| `--mock-engine` | Replaces PJSIP with `MockEngine` (registers after 1 s, connects calls after 2 s; password `wrong` or a domain containing `fail` returns `403`). |
| `--demo-state <name>` | Seeds sample data in a temporary directory over `MockEngine` without touching Keychain. |
| `--data-dir <path>` | Redirects JSON stores to `<path>`. |
| `--snapshot <prefix>` | Saves PNG snapshots of open windows after `--snapshot-after <sec>` (default 6 s) and exits. |
| `--appearance light\|dark` | Forces light or dark appearance (append `-AppleLanguages "(ru)"` for Russian). |
| `--log-level 0–6` | Sets PJSIP log verbosity (accepted in `release` builds as well). |

Named demo states (first launch, active calls and conferences, settings panes, quick keys, `MockDirectory` lookups, SIP `MESSAGE` threads, and diagnostics) are defined in `Sources/MacroSIPApp/Model/DemoState.swift` and its extensions (`DemoState+Messages.swift`, etc.). The automated `selftest`, `directory-selftest`, and `messages-selftest` states exercise `AppModel` flows and print `PASS`/`FAIL`:

```sh
timeout 60 dist/MacroSIP.app/Contents/MacOS/MacroSIP --demo-state selftest
timeout 30 dist/MacroSIP.app/Contents/MacOS/MacroSIP --demo-state contacts \
  --appearance dark -AppleLanguages "(ru)" --snapshot /tmp/shots/contacts --snapshot-after 3
```

## String validation (`scripts/check-strings.sh`)

Checks every key in `Model/Strings.swift` against `en.lproj` and `ru.lproj` (`Localizable.strings` and `Localizable.stringsdict`), catching missing, unused, or duplicate keys, incomplete plural forms (`one`/`other` for `en`, `one`/`few`/`many`/`other` for `ru`), and mismatched positional placeholders. Because `ci.yml` does not execute this script, run `scripts/check-strings.sh` locally whenever localization files change.

## Continuous integration (`.github/workflows/ci.yml`)

Runs on every push and pull request targeting `main`:

- **`build` (`macos-15`, `arm64`)** — restores cached `third_party/{pjsip,deps}` keyed on the hash of `scripts/build-pjsip.sh`, `third_party/pjsip/config_site.h`, and `scripts/pjsip-patches/**`, runs `build-pjsip.sh`, `swift build`, `scripts/test.sh`, and `scripts/selftest-call.sh` (natively and with `SELFTEST_ARCH=x86_64` under Rosetta 2), packages the universal `MacroSIP.app` (`make-app.sh release`), and uploads the app and universal PJSIP artifacts.
- **`intel` (`macos-15-intel`, `x86_64`)** — downloads the universal PJSIP libraries and `MacroSIP.app` from `build`, verifies the bundle signature and launch, and runs `swift build`, `scripts/test.sh`, and `scripts/selftest-call.sh` natively on Intel.

See also [[Building]] and [[Contributing]].

Other pages: [[Home]] · [[Главная]] (Русский)
