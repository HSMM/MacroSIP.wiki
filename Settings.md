# Settings

Open **Settings** with `⌘,` from the app menu, the account pop-up, or the menu bar icon, or click the gear button in the main window's status bar. Changes apply immediately and save to `~/Library/Application Support/MacroSIP/settings.json` (alongside `accounts.json`, `contacts.json`, `calllog.json`, and `messages.json`), while passwords are stored in the macOS login Keychain (`com.hsmm.macrosip`).

## Tab overview

| Tab | What it controls | Details |
|---|---|---|
| **General** | Launch at login, menu bar and Dock behavior, Do Not Disturb, SIP `MESSAGE`, language, updates, URL handlers, and diagnostics. | Below on this page |
| **Accounts** | SIP accounts, transport, SRTP, IPv6, voicemail, and MicroSIP import. | [[Accounts]] |
| **Audio** | Microphone, speaker, ringtone device, HID headset buttons, hold music, sound events, and echo cancellation. | [[Audio]] |
| **Network** | STUN, ICE, local SIP port, keep-alive, `rport`, RTP port range, and DNS SRV. | Below on this page |
| **Codecs** | Audio codec priority in SDP and Opus options (FEC, DTX). | [[Audio]] |
| **Recording** | Output folder, automatic M4A call recording, mono/stereo layout, and in-call notice tone. | [[Calls]] |
| **Calls** | Incoming reject rules, call waiting, DTMF method, global hotkeys, and auto-answer. | [[Calls]], [[Incoming calls]] |
| **Quick keys** | Up to 12 speed-dial and BLF keys (`⌘1`–`⌘9`), side/bottom panel, and call pickup code. | [[Quick keys]] |
| **Directory** | Contact sorting, LDAP, CSV/JSON URL, Google Contacts, and macOS Contacts sources, and live search options. | [[Directory]], [[Contacts and call log]] |

## General

- **Startup and windows.** **Launch at login** registers MacroSIP as a macOS login item ([[Installation]]). **Keep running in the menu bar when the window is closed** (on by default) keeps accounts registered after closing the main window, and **Show icon in the Dock** hides or restores the Dock icon while keeping the menu bar icon visible ([[Menu bar]]).
- **Do Not Disturb.** Rejects incoming calls indefinitely or on a timer (**For 30 minutes**, **For 1 hour**, **Until tomorrow 9:00**) with a remaining-time countdown ([[Incoming calls]]).
- **Messages › Text messages (SIP MESSAGE)** (off by default). Enables the **Messages** tab, **Send Message** actions, and incoming message delivery; while off, incoming `MESSAGE` requests are dropped ([[Messages]]).
- **Language and updates.** **Language** selects **System**, **English**, or **Русский** (bundled localizations; applies after restart). **Updates** controls automatic checks, the **Include release candidates** channel, and manual **Check Now** ([[Installation]]).
- **Advanced** (collapsed by default):
  - **Links** — **Make Default** registers MacroSIP as the handler for `sip:`, `sips:`, and `tel:` links (noting if another app currently handles `tel:`), and **When a link is opened** chooses **Ask before calling**, **Call immediately**, or **Only fill the dial field**.
  - **Troubleshooting** — **Open Log Folder** (`~/Library/Logs/MacroSIP`, three 2 MB files, or 8 MB each in debug mode), **Copy Diagnostics** (redacted summary without passwords), **Debug mode** (disabled if `--log-level` was passed at launch), and **Create Archive…** (ZIP containing logs, diagnostics, and recent crash reports; includes phone numbers and server addresses without passwords, see [[Troubleshooting]]).

## Network

| Setting | Default | Valid values and behavior |
|---|---|---|
| **STUN server** | `stun.l.google.com:19302` | Host and port (empty disables STUN). Automatically bypassed for all IPv6 accounts and private IPv4 literal servers ([[Accounts]]). |
| **Use ICE** | off | Negotiates direct RTP media paths across NAT using the STUN server above. |
| **Local SIP port** | `0` (auto) | `0` (automatic free port) or `1024–65535`. Transport and SRTP are configured per account. |
| **Keep-alive interval** | `15` s | `0` (off) or `5–600` s; keeps NAT bindings open between registrations. |
| **Use rport** | on | Adds the `rport` parameter so servers reply to the client's observed external IP and port. |
| **Port range** (RTP) | `4000`, `1000` ports (`4000–4999`) | Start port and port count within `1024–65535` (minimum 8 ports; two ports per call). |
| **Use DNS SRV records** | off | Resolves SIP servers via DNS `SRV` records, falling back to the domain itself. |
| **Nameserver** | empty (system) | Up to 4 DNS server addresses (enabled when **Use DNS SRV records** is on). |

**Live updates vs. engine restart.** Changes to **Use rport**, **Use ICE**, and **Keep-alive interval** apply immediately. Changing the RTP **Port range**, **Use DNS SRV records** / **Nameserver**, **Local SIP port**, **STUN server**, or **Echo cancellation** in **Audio** requires a SIP engine restart and displays a banner with **Restart Now** (available when no calls are active).
