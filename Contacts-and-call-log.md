# Contacts and call log

Contacts and Call Log work without an account and remain usable during calls. When messaging is enabled ([[Messages]]), row context menus gain **Send Message**.

![Contacts with presence](https://raw.githubusercontent.com/HSMM/MacroSIP/main/docs/screenshots/light/contacts-presence.png?v=1)

## Contacts and presence

Open the contact card via **+**, `⌘E` (**Edit…**), or **Add to Contacts** from Call Log or directory results ([[Directory]]):

- **Profile and favorites** — circular photo (**Choose…**, saved to `photos/<id>.jpg`; initials otherwise), **Favorite** star (pins to **Favorites** while keeping alphabetical placement), **First name**, **Last name**, and **Organization**.
- **Phone numbers** — multiple numbers or SIP URIs labeled **Work**, **Mobile**, **Home**, **Other**, or **SIP**, with one **Default** (used by `↩`, double-click, and presence).
- **Options** — preferred **Account** (**Any (use default)** uses the outgoing default), **Watch presence** (default off), **Email**, and multi-line **Notes**.

Choose **First name** or **Last name** sorting (including letter headers) in **Settings › Directory › Contacts › Sort by**. Search (`⌘F`) matches names, organization, and numbers ignoring spaces, parentheses, and dashes; the context menu dials any number, picks a line via **Call from ▸**, or deletes (`⌘⌫`).

**Watch presence** shares SIP subscriptions with BLF keys ([[Quick keys]]). Publish your own status per account (**Publish my presence**, [[Accounts]]) and switch via **My Status** ([[Menu bar]]).

| Dot | Status | Meaning |
|---|---|---|
| Green | **Available** | Registered and idle. |
| Yellow | **Away** | Published Away. |
| Red | **Do Not Disturb** | On a call (Asterisk reports `busy`) or DND active. |
| Grey | **Offline** | Offline or no subscription response. |

## Call log

Call Log stores the last 1,000 calls with **All** / **Missed** filters; opening the tab clears missed badges on the tab, Dock, and menu bar. Double-click or `↩` calls back via the original call's account, and **Clear…** deletes history rows while keeping audio files. Names match any contact number or persist from directory lookups ([[Directory]]).

Rows with a recording (linked directly or matched by filename date, party, and direction, [[Calls]]) show an inline scrubbing player (paused when an incoming call rings) plus **Play recording** and **Show in Finder** in the context menu.

| Note | Cause |
|---|---|
| **Answered on another device** | Answered elsewhere (`CANCEL` with `Reason: SIP;cause=200`); `0:00`, not missed ([[Incoming calls]]). |
| **Rejected: rule** | Blocked by a deny rule (`603` or `433`, [[Incoming calls]]). |
| **Rejected: on another call** | Second call rejected (`486`) in single-call mode. |
| **Rejected: call limit** | Fifth concurrent call rejected (`486`). |
| **Connection lost** | Media unrecovered 60 s after a network change. |

## Storage and MicroSIP import

Data lives in `~/Library/Application Support/MacroSIP/`: `contacts.json` (unreadable files are backed up as `contacts.damaged-<date>.json`), `photos/<id>.jpg`, and `calllog.json`. Import MicroSIP `Contacts.xml` via **Settings › Accounts › Import from MicroSIP…** or `--import-microsip` ([[Accounts]]).
