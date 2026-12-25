# Quick keys

The Quick keys panel adds up to 12 speed-dial and **BLF** (Busy Lamp Field) buttons to the main window. Set **Settings › Quick keys › Show panel** to **Off** (default), **Right** (12-row column), or **Bottom** (three-column strip), or toggle **View › Show/Hide Quick Keys**; keys also appear in **Call › Quick keys**. Buttons require at least one enabled account.

`⌘1`–`⌘9` trigger slots 1–9 in list order while MacroSIP is frontmost, even when the panel is hidden (slots 10–12 are click-only; `Tab` and `Space` navigate an open panel). Edit inline or drag rows in **Settings › Quick keys** (or right-click a key for **Edit…** / **Remove**); reordering updates `⌘1`–`⌘9` immediately. All quick-key calls and BLF subscriptions use the **default outgoing account** ([[Accounts]]), independent of the main window's next-call picker.

## Key types

Action depends on whether a call is active. The three combined (**smart**) types suit colleagues' extensions, dialing when idle and transferring or conferencing during a call.

| Type | Idle | In a call |
|---|---|---|
| **Call** | Dials the number. | Holds the current call and dials. |
| **DTMF** | Dials digits as a number (e.g., `*8`). | Sends digits as DTMF on the active call. |
| **Blind transfer** | Dimmed. | Blind-transfers the active call immediately. |
| **Attended transfer** | Dimmed. | Holds the call, dials the target, and offers **Complete Transfer** ([[Calls]]). |
| **Add to conference** | Dimmed. | Calls the target and merges locally when answered. |
| **Call / Blind transfer** *(smart)* | As **Call**. | As **Blind transfer**. |
| **Call / Attended transfer** *(smart)* | As **Call**. | As **Attended transfer**. |
| **Call / Conference** *(smart)* | As **Call**. | As **Add to conference**. |

## BLF indicators and call pickup

Enabling **BLF** monitors the line through the shared `PresenceRegistry`, sharing SIP subscriptions with **Watch presence** contacts ([[Contacts and call log]]).

| Dot | Tooltip | Line state |
|---|---|---|
| Green | **Available** | Registered and idle. |
| Red | **On the phone** | Busy on a call. |
| Orange, blinking | **Ringing** | Incoming call ringing (requires PBX call-state or dialog notifications). |
| Grey | **No information** | No subscription reply; the button still dials. |

Clicking a blinking orange (**Ringing**) key prepends **Pickup code** from **Settings › Quick keys** (default `*8`) to the URI user part, dialing `<code><user>@<host>` (e.g., `*8101@pbx.example.com`). An empty number dials the code alone for group pickup.

## Storage

Keys, panel position, and pickup code live in `~/Library/Application Support/MacroSIP/settings.json`. Background global hotkeys are covered in [[Calls]].
