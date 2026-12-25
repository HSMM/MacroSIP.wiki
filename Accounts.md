# Accounts

MacroSIP can register multiple SIP accounts at the same time, with one marked as the **default for outgoing calls**.

![Account pop-up](https://raw.githubusercontent.com/HSMM/MacroSIP/main/docs/screenshots/light/account-popup.png?v=1)

## Adding an account

Open the account editor from the first-launch screen (**Add Account…**), **Settings › Accounts** (**+**, **Edit…**, or double-click), or the account pop-up (**Account Settings…**, `⌘,`). Most setups only need **Account name**, **SIP server** (hostname or IP), **Username**, and **Password** (stored in the macOS login Keychain). Turning off **Enabled** suspends registration and calls while keeping the account's settings.

Click **Test** to run a temporary registration without saving; it reports server latency (`120 ms`), a rejection code (`401`, `403`), or a timeout. In **Settings › Accounts**, drag rows to set the display order used in the pop-up and status bar (a **Filter accounts** field appears at 8+ accounts), or click **−** to delete an account and its Keychain password while preserving call history.

## The Advanced group

The collapsed **Advanced** section expands automatically whenever any field differs from its default.

| Setting | Purpose | Default |
|---|---|---|
| **Display name** | Caller name sent in the `From` header on outgoing calls (since 26.3.3). | empty |
| **Auth username** | Digest authentication login when different from **Username**. | empty |
| **Domain** | Domain used to build SIP URIs (defaults to **SIP server** when empty). | empty |
| **Outgoing proxy** | Signaling route, for example `sip:proxy.example.com;lr`. | empty |
| **Transport** | `UDP`, `TCP`, or `TLS`. | `UDP` |
| **IP protocol** | **Auto**, **IPv4 only**, or **IPv6 only**. | Auto |
| **Media encryption (SRTP)** | **Disabled**, **Optional**, or **Mandatory** (independent of transport). | Disabled |
| **Registration expiry** | `REGISTER` refresh interval, 60–3600 s. | `300` |
| **Verify server certificate** | Validates the TLS certificate chain against macOS system roots. | on |
| **Voicemail number** | Number or URI (such as `*97`) dialed from the menu bar and status bar. | empty |
| **Voicemail indicator (MWI)** | Subscribes to `message-summary` and accepts unsolicited MWI notices ([[Incoming calls]]). | on |
| **Register with server** | When off, sets the account to **Outgoing only** (skips `REGISTER` and incoming calls). | on |
| **Default for outgoing calls** | Assigns the primary outgoing account (clears the previous default). | on for 1st |
| **Publish my presence** | Publishes **Available**, **Away**, or **Do Not Disturb** to watchers. | off |

## IPv6, TLS 1.3, and STUN bypass

- **IPv6.** **Auto** selects the address family from an IP literal or `getaddrinfo` order (starting with IPv4 when DNS SRV is enabled without an explicit port) and falls back to the other family on timeout. On network changes, MacroSIP re-evaluates the selection and unregisters the old binding first without interrupting active calls. Tested on `loopback` only so far.
- **TLS 1.3 and PQC.** Only TLS 1.2 and 1.3 are permitted (TLS 1.0/1.1 are disabled). In TLS 1.3, OpenSSL 3.5 offers the hybrid post-quantum group `X25519MLKEM768` by default and validates server certificates against the macOS system root bundle (`ca-roots.pem`). Disable **Verify server certificate** only for trusted self-signed servers.
- **STUN bypass.** The STUN server from **Settings › Network** ([[Settings]]) is bypassed automatically for all IPv6 accounts and for private IPv4 servers when the registrar (and outgoing proxy, if set) is an IP literal in `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `100.64.0.0/10`, `127.0.0.0/8`, or `169.254.0.0/16`. Hostname-addressed servers continue to use STUN.

## Importing from MicroSIP

**Settings › Accounts › Import from MicroSIP…** reads `MicroSIP.ini` (up to 1 MB / 1,000 accounts; on Windows, stored next to `MicroSIP.exe` or in `%APPDATA%\MicroSIP`) and an adjacent `Contacts.xml` (up to 10 MB / 20,000 contacts; replaceable or optional), previewing duplicates and warnings before saving. Passwords cannot be decrypted from MicroSIP, so accounts are imported disabled with status **Needs password** (entries without a server become **Outgoing only** without a password; entries missing both server and domain are skipped).

Command-line import (quit MacroSIP first when writing to the default profile; passing a custom `--data-dir` leaves the running app untouched):

```sh
/Applications/MacroSIP.app/Contents/MacOS/MacroSIP --import-microsip <MicroSIP.ini> [--contacts <Contacts.xml>] [--data-dir <dir>] [--dry-run]
```

`--dry-run` prints the import report without writing files. Exit codes: `0` on success, `1` on error or if MacroSIP is running, `2` on invalid arguments.

## Status bar and statuses

In the account pop-up above the dial field, clicking an account selects it **for the next call only**, while the switch on the right toggles it on or off in place (with 8+ accounts, a **Search accounts** box appears and enabled accounts sort first). The status bar at the bottom of the main window displays enabled accounts individually (1–3) or as a single summary from four upward (`4 of 6 online · 2 failed`), with the voicemail envelope badge ([[Incoming calls]]), Quick keys button ([[Quick keys]]), and **Settings** gear on the right.

| Indicator | Status | Meaning |
|---|---|---|
| Green dot | `Registered` | `REGISTER` accepted by the server. |
| Orange dot | `Registering…` | Request sent, awaiting server reply. |
| Orange dot | `retry in 8 s`, `Reconnecting…` | Transient failure (timeout, `5xx`, network drop); retries with backoff. |
| Red dot | `403`, `401`, etc. | Server rejected registration (usually credentials); **Settings** offers **Retry**. |
| Hollow grey dot | `Outgoing only` / `Disabled` | Registration is off (`Disabled` appears in **Settings** only). |
| Orange dot | `Needs password` | Imported MicroSIP account awaiting a saved password (**Settings** only). |
| Grey icon | `No network` | No active network route; registration resumes automatically. |
