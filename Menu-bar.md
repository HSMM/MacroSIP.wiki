# Menu bar

MacroSIP places a handset icon in the macOS menu bar from first launch, showing registration status and missed calls and letting you dial or switch presence even when the main window is closed.

## Icon states

| State | Appearance | When shown |
|---|---|---|
| Offline | Outline handset | No accounts exist or none are registered. |
| Registered | Solid handset | At least one account is registered. |
| On call | Solid handset with timer (`04:12`) | Active call in progress; clicking brings the main window forward. |
| Missed | Red badge count on handset | Unseen missed calls (yields to the call timer during a call; clears when opening the **Call Log** tab). |
| Do Not Disturb | Crescent moon beside handset | Do Not Disturb is active. |
| No network | Slashed outline handset | The Mac has no network path. |

## Menu items

| Item | Behavior |
|---|---|
| Account rows | Status dot, name, and address for each enabled account (with red error code on failure). Clicking opens that account in **Settings › Accounts** ([[Accounts]]). |
| **Voicemail** | Shown for enabled accounts with a **Voicemail number** (count supplied via MWI, [[Incoming calls]]; dimmed at `0`). Clicking dials voicemail. |
| Quick dial | Enter a number or SIP URI and press `Return` to call through the default outgoing account (contact suggestions appear in the main window only; disabled when no accounts exist). |
| **Recent Calls** | Last 5 calls (missed calls in red); clicking calls back through that entry's account. |
| **Do Not Disturb ▸** | **Off**, **On**, **For 30 minutes**, **For 1 hour**, **Until tomorrow 9:00** (shows remaining time on a timer). Rejects calls with `486 Busy Here` and publishes Do Not Disturb. |
| **My Status ▸** | **Available**, **Away**, **Do Not Disturb** — publishes presence to watchers ([[Contacts and call log]]) on accounts with **Publish my presence** on, synced with Do Not Disturb (a timed DND restores your prior status when it expires). |
| **Show MacroSIP** (`⌘0`) | Opens the main window. |
| **Settings…** (`⌘,`) | Opens **Settings** ([[Settings]]). |
| **Quit MacroSIP** (`⌘Q`) | Quits the app (asks for confirmation during an active call). |

## Badges and background mode

- **Dock badge vs. menu bar icon.** The menu bar icon counts **unseen missed calls only**. The red Dock badge totals unseen missed calls (cleared by opening the **Call Log** tab) plus, when messaging is enabled, unread messages (decremented as you read conversations, [[Messages]]).
- **Window close and Dock visibility.** In **Settings › General** ([[Settings]]), **Keep running in the menu bar when the window is closed** is on by default (`⌘W` leaves accounts registered and incoming calls still open the floating call panel, [[Incoming calls]]). When **Show icon in the Dock** is off, reopen the main window via `⌘0`; missed-call counts remain visible on the menu bar icon.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `⌥⌘D` | Toggle Do Not Disturb (**Call** menu). |
| `⌘0` | Show the main MacroSIP window. |
| `⌘,` | Open **Settings**. |
| `⌘Q` | Quit MacroSIP. |
| `⌘1`–`⌘9` | Trigger Quick keys 1–9 while MacroSIP is frontmost ([[Quick keys]]). |
