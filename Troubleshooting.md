# Troubleshooting

## First launch and macOS 27 crash

- **Gatekeeper blocks launch.** Builds use ad-hoc signing without Apple notarization. Control-click `MacroSIP.app` in Applications and choose **Open**, or run `xattr -dr com.apple.quarantine /Applications/MacroSIP.app` ([[Installation]]). In-app updates launch without prompting.
- **Crash on launch on macOS 27 (`≤ 26.3.1`).** With **Headset buttons** on by default, builds `26.3.1` and older crashed ~0.5 s after startup (`Device has already been activated/cancelled`). Fixed in `26.3.2` ([#14](https://github.com/HSMM/MacroSIP/issues/14)) — update via DMG or Homebrew ([[Installation]]). On older builds, disable headset buttons in `~/Library/Application Support/MacroSIP/settings.json`:
```json
{"audio":{"headsetButtons":false}}
```

## Microphone permission

Starting in `26.4.3`, MacroSIP requests microphone access only when placing or answering a call (incoming ringing never prompts). If callers cannot hear you and the call panel shows **Microphone access is off**, enable MacroSIP in **System Settings › Privacy & Security › Microphone** and check the meter in **Settings › Audio** ([[Audio]]). Ad-hoc signing causes macOS to prompt again on the first call after each update.

## Registration errors and TLS

| Status | Cause and fix |
|---|---|
| `401 Unauthorized`, `403 Forbidden` | Credentials rejected. Verify **Username**, **Password**, and **Auth username** (**Advanced**), then click **Test**. |
| `No response`, `retry in … s`, stuck `Registering…` | Server unreachable. Check host, port, **Transport** (UDP/TCP/TLS), firewall rules, and **STUN server**. MacroSIP retries with exponential backoff ([[Accounts]]). |

For **Transport: TLS**, only TLS 1.2 and 1.3 are active (TLS 1.0/1.1 are disabled; OpenSSL 3.5 offers hybrid `X25519MLKEM768` key exchange). Server certificates are verified against `ca-roots.pem`: hostname mismatches, expired certificates, or self-signed certificates halt registration without retry. For a trusted self-signed server, turn off **Verify server certificate** under **Advanced**.

## One-way audio and network drops

- **One-way or missing audio.** Configure a **STUN server**, enable **Use ICE**, and keep **Use rport** on, allow UDP on your local SIP port and RTP range `4000–4999`, and verify audio devices ([[Audio]]).
- **Drops on network changes.** On IP changes or wake, the engine immediately re-registers and sends a `re-INVITE`. If RTP remains absent for `60 s`, the call ends with `Connection lost`. Behind short NAT timeouts, lower **Keep-alive interval** in **Settings › Network** ([[Settings]]).

## Headsets, hold music, and ringtone

- **Headset buttons.** Confirm **Headset buttons** is on in **Settings › Audio** and lists your USB device (Bluetooth HFP buttons are handled by macOS and unsupported; audio auto-switch works separately). For USB devices exposing call controls on a Consumer Control collection (`0x0C/0x01`), macOS prompts for **Input Monitoring**: MacroSIP reads only Telephony page (`0x0B`) buttons (keystrokes are ignored), and denying access disables buttons on that device (`headset buttons: cannot open …` or `refused LED …` in the log).
- **Hold music.** Check that **Source** in **Settings › Audio › Hold music** is **Built-in** or a valid file. Many PBXs replace endpoint hold audio with server music; hold music plays only to the remote party.
- **Ringtone.** Test with **Play**, and check **Volume**, **Ringtone device**, and format (WAV, AIFF, M4A, MP3; unreadable files keep the previous choice, [[Audio]]). Releases before `26.3.0` always rang with the default melody ([[Installation]]).

## Messages and directories

- **Message shows Sent, but SMS fails to arrive.** **Sent** confirms a `2xx` SIP response from the server; phone delivery depends on the PBX, modem, and carrier (SIP rejections display **Not sent** with **Retry**). If the **Messages** tab is missing, turn on **Text messages (SIP MESSAGE)** in **Settings › General** ([[Messages]]).
- **Caller names.** Resolved in order from the SIP display name, local contacts, and search-only directories within a `1 s` budget ([[Directory]]).

| Directory error | Cause and fix |
|---|---|
| `Cannot connect to …` / missing `ldap://` scheme | Host or port unreachable, or **Server** lacks `ldap://` or `ldaps://`. |
| `Timed out` | No response within `3 s` during search (`30 s` during import). |
| `Invalid bind DN or password` | LDAP bind rejected; leave **Bind DN** empty for anonymous search. |
| `HTTP 404` / CSV or JSON errors | Feed URL unreachable, CSV missing a number column, or malformed JSON contact array. |
| `Access denied` / `Sign in required` | macOS Contacts denied in System Settings, or Google token missing/revoked (**Sign In…**). |
| `Google sign-in is not configured in this build` | Build compiled without a Desktop Google OAuth client ID. |

Raw LDAP library messages appear untranslated; after any error, MacroSIP skips that source for `60 s` before retrying.

## Logs, Debug mode, and diagnostics archive

MacroSIP writes `~/Library/Logs/MacroSIP/MacroSIP.log` (`3 × 2 MB`; `3 × 8 MB` in **Debug mode** or log level `≥ 4`) and logs to unified logging (`com.hsmm.macrosip`). **Settings › General › Advanced** provides **Open Log Folder** and **Copy Diagnostics**. Lock log level `0–6` at launch via `open /Applications/MacroSIP.app --args --log-level 5` or `MACROSIP_LOG_LEVEL` and `MACROSIP_LOG_DIR` (disabling the **Debug mode** toggle and showing the active level).

To capture SIP traces, enable **Debug mode** (applies immediately and persists across launches), reproduce the issue, click **Create Archive…** (`MacroSIP-diagnostics-YYYYMMDD-HHmm.zip`), and turn **Debug mode** off. The ZIP contains `logs/`, `diagnostics.txt`, and up to 5 `.ips` crash reports from the last 30 days (`crash-reports/`). Archived copies redact (`<redacted>`) `Digest`, `Basic`/`Bearer` headers, keys matching `password`/`passwd`/`pwd`/`secret`/`token`, URL passwords, query parameters `key`/`api_key`/`auth`/`sig`/`code`/`sid`, and SIP `MESSAGE` bodies while leaving local files untouched. Phone numbers, usernames, and server addresses remain — share archives only with trusted recipients.

## Where data is stored

| Data | Location |
|---|---|
| Databases and settings | `~/Library/Application Support/MacroSIP/`: `accounts.json` (passwords excluded), `contacts.json` and `photos/<id>.jpg`, `calllog.json`, `messages.json`, `settings.json` (including quick keys), `ca-roots.pem`, `ringtone.wav`. Writes are atomic; corrupted files are set aside as `<name>.broken-<date>.json` or `contacts.damaged-<date>.json`. |
| Passwords and tokens | Login Keychain: `com.hsmm.macrosip` (SIP and LDAP bind passwords) and `com.hsmm.macrosip.google` (Google OAuth token). |
| Recordings and logs | Recordings: `~/Music/MacroSIP Recordings` (or the folder chosen in **Settings › Recording**). Logs: `~/Library/Logs/MacroSIP/`. |

To migrate to another Mac, copy `~/Library/Application Support/MacroSIP/` and re-enter your passwords.

## Reporting an issue

Open an issue at [github.com/HSMM/MacroSIP/issues](https://github.com/HSMM/MacroSIP/issues) with your MacroSIP and macOS versions, **Copy Diagnostics** output, reproduction steps with failure timestamp (or a diagnostics archive), and PBX type. Planned work is tracked in [ROADMAP.md](https://github.com/HSMM/MacroSIP/blob/main/docs/ROADMAP.md).

Other pages: [[Home]] · [[Главная]] (Русский)
