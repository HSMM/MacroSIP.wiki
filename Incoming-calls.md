# Incoming calls

![Incoming call with auto-answer](https://raw.githubusercontent.com/HSMM/MacroSIP/main/docs/screenshots/light/incoming-auto-answer.png?v=1)

## Call panel and notifications

When MacroSIP is visible and frontmost, incoming calls appear in the Dialpad tab. When hidden, minimized, or behind another app, a draggable floating panel appears across all Spaces without stealing keyboard focus, paired with an alert notification actionable from Notification Center and the Lock Screen. The ringtone plays on the ringtone device ([[Audio]]), and caller names resolve from SIP display name, contacts, or directory sources (up to 1 s lookup, [[Directory]]).

In **Settings › Calls › During a call**, **Bring the main window to the front on an incoming call** (default off) orders the main window forward alongside the floating panel without activating MacroSIP or interrupting typing elsewhere. There too, **When a call comes in during a call** controls second calls: **Call waiting (tone and window)** plays a brief earpiece tone with **Decline**, **Hold & Answer**, and **End Current & Answer**; **Window only** plays the ringtone; **Busy (single-call mode)** replies with `486 Busy Here` ([[Calls]]).

Before macOS microphone permission is granted, incoming calls ring in output-only mode and stop immediately on `CANCEL`. Permission is requested only when clicking **Answer**, **Hold & Answer**, or **End Current & Answer**; a `CANCEL` during that prompt leaves any active call untouched without an error banner.

| Shortcut | Action |
|---|---|
| `⌘↩` (or `↩` in the frontmost main window) | Answer. |
| `⌘.` | Decline (`486 Busy Here`, logged as missed). |
| `Esc` | Silence the ringtone while keeping the call ringing. |

## Auto-answer

In **Settings › Calls › Auto-answer**, set **Answer incoming calls automatically** to **Off** (default), **All calls**, or **Contacts only**, with a **Delay before answering** of `1–60` s (default `5` s; shows a countdown with **Cancel**). **Honour the server's answer-after request** accepts `Call-Info: answer-after=N` (intercom/paging) from the account's own SIP server even when auto-answer is **Off**. Do Not Disturb overrides auto-answer, and second calls during an active call ring without auto-answering.

## Do Not Disturb

DND rejects incoming calls with `486 Busy Here` (logged as missed), publishes DND presence where enabled, and shows a crescent moon in the menu bar ([[Menu bar]]). Toggle it from the menu bar (**Do Not Disturb** / **My Status**), **Settings › General**, or `⌥⌘D`. Timed presets (**For 30 minutes**, **For 1 hour**, **Until tomorrow 9:00**) persist across restarts and restore your previous status afterward.

## Deny rules

**Settings › Calls › Incoming calls › Reject calls from** runs before DND and before ringing, leaving outgoing calls unaffected:

- **Nobody** (default)
- **Everyone** (`603 Decline`)
- **Numbers not in Contacts** (`603 Decline`)
- **Anonymous callers** (`433 Anonymity Disallowed` for withheld or empty numbers)

## Missed calls, log notes, and voicemail

Unanswered and declined calls increment the red badge on the Dock, menu bar, and Call Log tab. Calls answered on another endpoint (RFC 3326) are excluded: `CANCEL` with `Reason: SIP;cause=200` (distinct from `Q.850;cause=200`) logs a `0:00` **Answered on another device** entry without missed status, badge increment, or call-ended sound.

| Call log note | Cause |
|---|---|
| **Answered on another device** | `CANCEL` with `Reason: SIP;cause=200` (RFC 3326); `0:00`, not missed. |
| **Rejected: rule** | Blocked by a deny rule (`603` or `433`). |
| **Rejected: on another call** | Second call rejected (`486`) in **Busy (single-call mode)**. |
| **Rejected: call limit** | Fifth concurrent call rejected (`486`). |
| **Connection lost** | Media unrecovered 60 s after a network change. |

**Voicemail (MWI).** With **Voicemail indicator (MWI)** on (default; unsolicited `NOTIFY` accepted too, [[Accounts]]), the status bar shows an envelope with total new messages and the menu bar ([[Menu bar]]) lists per-account items. Both dial the account's **Voicemail number** (e.g., `*97`); enable **New voicemail** beeps in [[Audio]].
