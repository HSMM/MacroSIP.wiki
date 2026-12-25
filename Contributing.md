# Contributing

MacroSIP is distributed under the GNU GPLv2 or later (inherited from PJSIP): contributions are accepted under the same license, and bundled third-party code must be GPLv2+-compatible. Bug reports and feature ideas belong in [GitHub Issues](https://github.com/HSMM/MacroSIP/issues). Before starting work, check `docs/ROADMAP.md`, `docs/GLOSSARY.md`, `docs/DEVELOPMENT.md`, and `docs/adr/`.

## Workflow

- Submit changes via pull request to `main`. Before opening a PR, run `swift build`, `scripts/test.sh`, `scripts/selftest-call.sh`, and `scripts/check-strings.sh` locally; both CI jobs (`build` on `arm64` and `intel` on `x86_64`) must pass ([[Testing]]).
- Record architectural changes or new external dependencies in `docs/adr/`.
- Write commit messages in plain English, present tense, without trailers: start the subject line with the area (`Engine: retry REGISTER with backoff after a transport error`) and explain non-obvious context in the body.

## Code guidelines

- **Swift 6 and concurrency.** Keep `MacroSIPCore` independent of UI frameworks. PJSIP callbacks run on library worker threads: hop to `@MainActor` before mutating app state and avoid blocking a PJSIP thread on the main actor. Check `pj_status_t` on `pjsua_*` calls and wrap failures in `EngineError.pjsip` via `pj_strerror`.
- **`@Local` instead of `@State`.** To build with Xcode Command Line Tools alone (without the `SwiftUIMacros` plugin), store view-local SwiftUI state with `@Local` (`Sources/MacroSIPApp/Views/Components/Local.swift`).
- **Storage and compatibility.** Keep passwords and tokens exclusively in Keychain (`Storage/Keychain.swift`, `DirectoryCredentials`) and persist configuration and data as JSON. Decode missing keys in `Codable` structs with defaults and test backward compatibility in `SettingsCompatTests`.
- **Logging and tests.** Log through `AppLog` categories (`Platform/AppLog.swift`). Cover new engine logic with loopback or local-stub tests in `Tests/MacroSIPCoreTests/` (plus a `scripts/selftest-call.sh` check when call flows change) and add a scenario in `DemoState.swift` for new UI states.

## Localization

MacroSIP ships English (`en`) and Russian (`ru`); all user-facing strings pass through `L` (`Sources/MacroSIPApp/Model/Strings.swift`):

1. Add a property or method on `L` with a dotted key (use `%1$@`, `%2$@`, `%lld` when interpolating two or more arguments).
2. Add translations in `Resources/{en,ru}.lproj/Localizable.strings` or plural rules in `Localizable.stringsdict` (`one`/`other` for `en`, `one`/`few`/`many`/`other` for `ru`). Leave protocol names, codec identifiers, log lines, and diagnostics untranslated.
3. Run `scripts/check-strings.sh` locally (outside `ci.yml`) and check Russian layout with `-AppleLanguages "(ru)"`.

## Common extensions

- **Setting** — add the field with a tolerant `init(from:)` in `AppSettings.swift` (plus a `SettingsCompatTests` case), apply it in `AppModel+Engine.swift` (list restart-requiring fields in `NetworkSettings.needsRestart(from:)`), add the control in `Views/Settings/`, and localize via `L`.
- **Audio codec** — set `PJMEDIA_HAS_<NAME>_CODEC 1` in `third_party/pjsip/config_site.h` and run `scripts/build-pjsip.sh`; sync `pjsipLibraries` in `Package.swift` with `third_party/pjsip/LINKFLAGS` (`rm -rf .build && swift build`), add the codec ID to `Engine.optionalCodecs` and `CodecCatalog` (`Views/Settings/CodecsPane.swift`), and write a loopback negotiation test (for royalty-free codecs bundled in `pjproject`, excluding G.729).
- **Directory source** — add a `DirectorySourceKind` case and an optional config field on `DirectorySource` decoded with `try?`, implement `DirectoryProvider` (storing secrets via `DirectoryCredentials`), wire it into `DirectoryService.defaultProvider`, add `Directory*Tests` coverage, and expose its fields in `Views/Directory/DirectorySourceSheet.swift`.
- **Wiki site** — build the public documentation site (`https://hsmm.github.io/MacroSIP/wiki/`) from a wiki clone with `scripts/build-wiki-site.py <wiki-clone> <output-dir>`, driven by the section lists on `Home.md`, `Главная.md`, and `首页.md`.

See also [[Architecture]], [[Building]], [[Testing]], [[Releasing]].

Other pages: [[Home]] · [[Главная]] (Русский)
