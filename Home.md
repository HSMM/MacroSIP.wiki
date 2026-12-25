# MacroSIP

MacroSIP is a native SIP softphone for macOS 14+ (Apple Silicon and Intel) built with Swift, SwiftUI, and [PJSIP](https://github.com/pjsip/pjproject) 2.17. It registers multiple SIP accounts simultaneously, handles up to four concurrent calls with hold, transfer, local conference, and M4A recording, supports SIP `MESSAGE` text chats, and runs from a compact window or the menu bar.

## Versions

Current release: **26.4.3** (`YY.MINOR.PATCH`) · [release notes](https://github.com/HSMM/MacroSIP/releases) · [roadmap](https://github.com/HSMM/MacroSIP/blob/main/docs/ROADMAP.md).

## User guide

- [[Installation]] — Homebrew and DMG install, first launch, automatic updates.
- [[Accounts]] — PBX setup, transport, SRTP, IPv6, and MicroSIP import.
- [[Calls]] — dialing, hold, DTMF, transfer, conference, recording, and global hotkeys.
- [[Incoming calls]] — auto-answer, Do Not Disturb, reject rules, and voicemail.
- [[Contacts and call log]] — contacts, favorites, presence, call history, and recordings.
- [[Messages]] — SIP `MESSAGE` chats, PBX SMS, and delivery states.
- [[Asterisk-and-FreePBX-SMS]] — PJSIP endpoint and dialplan setup for SMS forwarding.
- [[Directory]] — live search and import from LDAP, CSV/JSON URLs, Google, and macOS Contacts.
- [[Quick keys]] — speed dial and BLF, call pickup, `⌘1`–`⌘9`.
- [[Audio]] — audio devices, HID headset controls, ringtones, echo cancellation, codecs, and NAT.
- [[Settings]] — overview of all nine settings tabs and network parameters.
- [[Menu bar]] — status bar item, quick dial, background mode, and Dock badge.
- [[Troubleshooting]] — microphone access, SIP and TLS errors, one-way audio, logs, and diagnostics.

## For developers

- [[Architecture]] — SwiftPM modules, `CPJSUA` and `CLDAP` C shims, PJSIP threading.
- [[Building]] — building OpenSSL, Opus, PJSIP 2.17, `MacroSIP.app`, and the DMG.
- [[Testing]] — Swift Testing suites, `selftest-call.sh` end-to-end call, and demo modes.
- [[Releasing]] — versioning, GitHub Actions release pipeline, Sparkle, and Homebrew.
- [[Contributing]] — code conventions, Swift 6 concurrency, and localization.

## Links

- Source code and releases: [github.com/HSMM/MacroSIP](https://github.com/HSMM/MacroSIP)
- Issues and feature requests: [github.com/HSMM/MacroSIP/issues](https://github.com/HSMM/MacroSIP/issues)
- License: GNU GPLv2+ (inherited from PJSIP)

Other languages: [[Главная]] (Русский) · [[首页]] (中文)
