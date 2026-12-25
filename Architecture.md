# Architecture

MacroSIP is a single SwiftPM package (`Package.swift`, `swift-tools-version: 6.0`, Swift 6, macOS 14+). Swift targets access PJSIP exclusively through the `CPJSUA` C target, and `MacroSIPApp` builds strictly on top of `MacroSIPCore`.

```
+----------------------------------------------------------------------+
|  MacroSIPApp  (SwiftUI + AppKit, Sparkle 2.7.3)                      |
|  AppModel · Views (@Local) · Platform (HID, Hotkeys, Menu) · Mocks   |
+----------------------------------------------------------------------+
|  MacroSIPCore  (Swift 6, UI-independent)                             |
|  Engine actor · Models · Storage & Keychain · Recording · Directory  |
+-----------------------------------+----------------------------------+
|  CPJSUA  (C shim to pjsua)        |  CLDAP  (C shim to libldap)      |
+-----------------------------------+----------------------------------+
|  PJSIP 2.17 + OpenSSL 3.5.9 + Opus 1.6.1 |  libldap from macOS SDK   |
|  universal static archives               |                           |
+-----------------------------------+----------------------------------+
   macrosip-cli -> MacroSIPCore      pjsip-smoke -> CPJSUA
   MacroSIPCoreTests -> MacroSIPCore
```

## Package targets

| Target | Path | Purpose |
|---|---|---|
| `CPJSUA` | `Sources/CPJSUA` | Umbrella header `CPJSUA.h` (`PJ_AUTOCONF=1`, `pjsua.h`) and `shim.c` (thread registration, blocking recorder close, tone and gain ports, `ToneOutput`, DTMF, IP-change, and DNS helpers). Links PJSIP archives (`pjsipLibraries`, mirrored from `third_party/pjsip/LINKFLAGS`) and `third_party/deps/universal/lib/{libopus.a,libssl.a,libcrypto.a}`. |
| `CLDAP` | `Sources/CLDAP` | Opaque-handle C wrapper over `libldap` from the macOS SDK. |
| `MacroSIPCore` | `Sources/MacroSIPCore` | `Engine` actor, domain models, JSON stores and Keychain access, recording conversion, directory service, and `Product.swift`. |
| `MacroSIPApp` | `Sources/MacroSIPApp` | Application target: `AppModel`, `Views/` (using `@Local` in place of `@State`), `Platform/`, `MockEngine`/`MockDirectory`, and `{en,ru}.lproj`. Links the binary `Sparkle 2.7.3` XCFramework. |
| `macrosip-cli` | `Sources/macrosip-cli` | Headless CLI over `MacroSIPCore` for live PBX debugging, `--import-microsip`, and `--selftest` (including the built-in `SIPStub` UDP registrar). |
| `pjsip-smoke` | `Sources/pjsip-smoke` | Static-link smoke check: initializes `pjsua` and prints its version, codecs, and audio devices. |
| `MacroSIPCoreTests` | `Tests/MacroSIPCoreTests` | Swift Testing suites for `MacroSIPCore` ([[Testing]]). |

## Engine (`MacroSIPCore`)

- **Threading and events.** `Engine` is an `actor` backed by a serial `DispatchQueue("macrosip.engine")`; every entry point calls `cpjsua_thread_register()` (thread-local `pj_thread_desc`) with `pjsua_config.thread_cnt = 1`. `pjsua` C callbacks emit immutable `EngineEvent` values through lock-protected `EngineBridge.shared` into the `Engine.events` `AsyncStream` and return immediately, scheduling actor work as idempotent `Task`s.
- **Calls and media.** `CallInfo` snapshots are addressed by `CallID(slot, serial)` (`pjsua` reuses slots, serials increase monotonically, and stale IDs throw `.noSuchCall`). `reconcileMedia()` converges conference-bridge ports and recorders. While microphone permission is `.notDetermined`, ringtones and audio tests play through output-only `ToneOutput`. Incoming deny rules and Do Not Disturb in `CallOptions` execute inside `on_incoming_call` before `180 Ringing`, and `CANCEL` with RFC 3326 `Reason: SIP;cause=200` marks the call as answered elsewhere.
- **Accounts, IPv6, and TLS.** `AccountMapping` builds `pjsua_acc_config` with passwords fetched from Keychain (disabled accounts stay out of `pjsua`; `registerWithServer = false` creates an outbound-only account). Accounts support dual-stack IPv4/IPv6 (UDP6/TCP6/TLS6, per-account `ipProtocol`, and STUN bypass for IPv6 and RFC 1918 IPv4 peers). TLS runs on OpenSSL 3.5 (TLS 1.3 and `X25519MLKEM768`, TLS 1.0/1.1 disabled): the primary transport verifies servers against macOS system roots (`ca-roots.pem`), while a second transport serves accounts with verification turned off.
- **Network, quality, presence, and messaging.** `NWPathMonitor` (`Engine+Network.swift`) invokes `pjsua_handle_ip_change` on route changes or wake and refreshes active calls via `re-INVITE`; transient `REGISTER` failures retry after 2, 4, 8, 16, 32, and 60 s, and an in-dialog `OPTIONS` watchdog probes silent calls. `CallQualityModel` polls RTCP statistics every 2 s to compute ITU-T G.107 MOS (good ≥ 3.8, fair ≥ 3.0). `PresenceRegistry` reference-counts subscriptions across contacts and quick keys, retrying reads on PJSIP mutex timeouts. Opt-in SIP `MESSAGE` text messaging enforces `maxMessageBytes = 2800`.

## Application, storage, and directory

`AppModel` (`@MainActor @Observable`) drives state over the `SIPEngine` protocol (`Engine` or `MockEngine`) across focused extensions (`+Engine`, `+Accounts`, `+Calls`, `+LiveCalls`, `+Messages`, `+Directory`, `+QuickKeys`, `+Headset`, `+Hotkeys`, and others), while `RecordingCoordinator` transcodes WAV recordings to M4A. `Platform/` contains AppKit integrations: menu bar (`StatusItemController`), floating incoming-call panel, notifications, USB HID headset buttons and LEDs (`HeadsetButtons`, matching individual `IOHIDDevice` services deduplicated by `IORegistryEntryID`), global shortcuts (`GlobalHotkeys` on Carbon `RegisterEventHotKey`), Sparkle, and `AppLog`.

- **Data, secrets, and logs.** `JSONStore<T>` writes atomically to `~/Library/Application Support/MacroSIP/`: `accounts.json`, `contacts.json` (plus `photos/<id>.jpg`), `calllog.json`, `messages.json`, and `settings.json` (including `AppSettings.quickKeys`; `QuickKeyStore` in Core is used only by standalone tools and tests). Corrupt JSON files are renamed `.broken-<timestamp>.json`. SIP passwords live in Keychain (`com.hsmm.macrosip`), while LDAP secrets and Google OAuth tokens go through `DirectoryCredentials` (`com.hsmm.macrosip.google`). Recordings default to `~/Music/MacroSIP Recordings`, and `~/Library/Logs/MacroSIP/MacroSIP.log` (`MACROSIP_LOG_DIR`) rotates across 3 files of 2 MB each (8 MB in debug builds or at log level ≥ 4).
- **Directory and localization.** The `DirectoryService` actor (`MacroSIPCore/Directory/`, wrapped by `LiveDirectory`) queries `MacContactsProvider`, `LDAPDirectoryProvider`, `URLDirectoryProvider` (CSV/JSON), and `GoogleDirectoryProvider` (full People API and loopback OAuth PKCE in `GoogleOAuth`, where `Configuration.clientID` defaults to `""` until configured) concurrently with a 3 s search deadline and 1 s caller-ID deadline; `DirectoryMerge` updates contact cards by phone number. English (`en`) and Russian (`ru`) ship as `Localizable.strings` and `Localizable.stringsdict` accessed via `L` (`Model/Strings.swift`), alongside `packaging/InfoPlist/<lang>.lproj/InfoPlist.strings`.

For deeper internals, see `docs/ENGINE.md`, `docs/DIRECTORY.md`, `docs/DEVELOPMENT.md`, and the architecture decision records in [`docs/adr/`](https://github.com/HSMM/MacroSIP/tree/main/docs/adr) (`0001`–`0014`).

See also [[Building]], [[Testing]], [[Releasing]], [[Contributing]].

Other pages: [[Home]] · [[Главная]] (Русский)
