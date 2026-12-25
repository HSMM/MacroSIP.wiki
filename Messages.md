# Messages

MacroSIP sends and receives plain-text SIP messages (out-of-dialog `MESSAGE`, RFC 3428) through a selected account, either via your SIP server or directly to a peer. SMS forwarded by Asterisk through `chan_dongle` use the same path in both directions ([[Asterisk-and-FreePBX-SMS]]).

Messaging is off by default. Turn on **Text messages (SIP MESSAGE)** in **Settings › General › Messages** (`⌘,`, [[Settings]]) to show the **Messages** tab and add **Send Message** to **Contacts** and **Call Log** context menus ([[Contacts and call log]]). Turning it off preserves conversation history in `messages.json` for later while dropping and logging incoming `MESSAGE` requests.

## Conversations and sending

Threads are grouped by `(account, peer)`, so messaging the same number through two accounts keeps two separate conversations. Each row displays the peer's name (matched contact, SIP display name, or number), account, last message preview, timestamp, and unread count.

Click **New Message** (requires at least one enabled account) and enter a number, extension (`102`), `sip:`/`tel:` URI, or contact/directory name ([[Directory]]) in **To:**; any number currently in the dial field is pre-filled. Outgoing messages use the account selected in the main window header, or the log entry's own account when started from **Call Log**. Disabled or removed accounts leave existing threads read-only.

| Action | Control |
|---|---|
| Send or insert a line break | `Return` sends; `Shift-Return` or `Option-Return` adds a new line. |
| Return to list | `Escape` or the back arrow (drafts are kept). |
| Call or manage number | Handset button in the header, or **Call**, **Copy Number**, and **Add to Contacts** in the row menu. |
| Copy or delete | Bubble menu: **Copy Text**, **Delete Message**. `⌘⌫` or **Delete Conversation…** removes the thread locally. |

## Delivery statuses

| Status | Meaning |
|---|---|
| **Sending…** | Waiting for a SIP response. |
| **Sent** | The server or peer returned `2xx` (shown under your last outgoing message). Confirms server acceptance only, **not** SMS delivery to a recipient's phone. |
| **Not sent · reason** | SIP rejection (`404 Not Found`, `408 Request Timeout`, `480 Temporarily Unavailable`), `No connection`, or `Interrupted` if MacroSIP quit mid-send. **Retry** resends the text at the end of the thread. |

## Badges, notifications, and sound

- **Badges.** The **Messages** tab badge counts unread messages; the Dock badge combines missed calls and unread messages; the menu bar icon counts missed calls only ([[Menu bar]]).
- **Notifications.** Silent macOS notifications group by thread and clear when you read or delete the conversation. A thread counts as read (and suppresses notifications) only while open in the active, key, unoccluded main window on an unlocked screen.
- **Sound and DND.** **New message** (**Settings › Audio › Sound events**, off by default, [[Audio]]) plays at most once every 2 seconds. During **Do Not Disturb** ([[Incoming calls]]), messages are saved and counted silently.

## Protocol and limits

- Each message accepts up to **2800 bytes** of UTF-8 (~1400 Cyrillic characters; longer drafts show `Too long to send` and block sending). `messages.json` retains up to **5000** messages.
- Outgoing messages use `text/plain;charset=utf-8`. Incoming `application/im-iscomposing+xml` payloads return `200 OK` and are ignored; other MIME types return `415`. PJSIP logs redact `MESSAGE` bodies as `…`.
- Group chats, attachments, typing indicators, end-to-end encryption, delivery receipts (IMDN), in-call messaging, clickable links, and multipart SMS concatenation are unsupported (long SMS segments arrive separately).

If a message shows **Sent** without reaching the phone, see [[Troubleshooting]].

Other pages: [[Home]] · [[Главная]] (Русский)
