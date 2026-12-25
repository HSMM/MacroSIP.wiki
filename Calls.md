# Calls

MacroSIP handles up to four concurrent calls: one active and up to three on hold (a fifth is rejected with `486 Busy Here` as **Rejected: call limit**). During a call, the Dialpad tab becomes the call panel while other tabs show a compact bar with caller name, timer, and hang-up button. Transitions and indicators respect macOS **Reduce Motion**.

![Several calls](https://raw.githubusercontent.com/HSMM/MacroSIP/main/docs/screenshots/light/dialpad-calls.png?v=1)

## Dialing

Enter a number, name (autocompleted from contacts and external sources, [[Directory]]), or `sip:`/`tel:` URI; spaces and dashes are ignored, and bare numbers resolve against the outgoing account chosen above the field ([[Accounts]]). On the dial pad, long-press `0` for `+`, or click **Call** on an empty field to redial. Double-click or press `↩` in Contacts or Call Log (Call Log dials via the original call's account, [[Contacts and call log]]). Once MacroSIP is set in **Settings › General › Links › Make Default**, `sip:`, `sips:`, and `tel:` links prefill the dial field for review.

macOS requests microphone access just in time when you place or answer a call, leaving the microphone closed at launch and while incoming calls ring. If a caller sends `CANCEL` while the system prompt is open, an active call continues untouched without an error banner.

## Call controls

The panel shows line state (including up to 60 s of media recovery after a network change), account chip (when two or more accounts are enabled), codec and signal bars, **SRTP** lock when encrypted, and volume popover. USB headset controls are covered in [[Audio]].

| Button | Action |
|---|---|
| **Mute** (`⌘⇧M`) | Toggles microphone mute while MacroSIP is frontmost. |
| **Hold** / **Resume** | Disconnects mic and speaker while keeping the SIP session and playing hold music (**Settings › Audio › Hold music**, [[Audio]]; some PBXs play their own, [[Troubleshooting]]). Resuming holds the active call. |
| **Transfer** | Opens the blind/attended transfer popover. |
| **Keypad** | Opens the DTMF pad (Mac digit keys also send tones while the main window is key). **Settings › Calls › DTMF method**: **Automatic** (RFC 2833, fallback SIP INFO), **RFC 2833**, **SIP INFO**, or **In-band**. |
| **Record** | Starts or stops recording the active call. |
| **Merge** | Joins all answered calls into a local conference. |
| **End Call** (`⌘D`) | Ends the active call; each row's red button drops that line only. |

## Blind and attended transfer

Enter a number, URI, or contact name in **Transfer**:

- **Transfer Now** (`↩`) — blind transfer; hands the call over immediately.
- **Call First** — attended transfer; holds the caller and dials the target for consultation. **Complete Transfer** connects both parties and leaves the call; **Cancel** drops the consultation and resumes the original call.

## Several calls

Dialing during a call holds the current line; click any held row (or **Resume**) to switch.

- **Local conference.** **Merge** mixes all answered calls (resuming held lines) locally via PJSIP. **Split** puts one participant on hold, the row's red button drops that leg, and **End Conference** hangs up all legs.
- **Second incoming call.** Set in **Settings › Calls › During a call › When a call comes in during a call**: **Call waiting (tone and window)** plays a short earpiece tone, **Window only** uses the ringtone, and **Busy (single-call mode)** rejects with `486 Busy Here` (**Rejected: on another call**). See [[Incoming calls]].

## Volume and call quality

The speaker icon opens **Call volume** with **Speaker** and **Microphone** sliders (`0–200%`, default `100%`, persisted; **Reset** restores `100%`). `⌘↑` and `⌘↓` step speaker volume by `10%`; ringtone volume is in [[Audio]].

RTCP statistics update the quality bars every 2 s (hover for loss, jitter, RTT, and MOS). Sustained degradation shows a **Poor connection** warning naming the worst metric; unrecovered media after 60 s ends the call with **Connection lost**.

## Recording

![Active call with recording](https://raw.githubusercontent.com/HSMM/MacroSIP/main/docs/screenshots/light/call-recording.png?v=1)

Record manually via **Record** or automatically via **Settings › Recording › Record all calls automatically**; hold intervals are omitted.

- **Channels.** **Mono** mixes both sides; **Stereo** puts your mic on the left and remote party (or conference) on the right, written from one audio stream so channels stay aligned across silence and hold/resume.
- **Notice tone.** **Play a notice tone while recording** (default off) plays a beep to both sides and into the file 1 s after start and every `5–60` s (default `15` s), pausing on hold.
- **Files.** Saved as M4A (AAC) in `~/Music/MacroSIP Recordings` (or a chosen folder), falling back to WAV if conversion fails. Playback and **Show in Finder** live in Call Log ([[Contacts and call log]]).

## Global hotkeys

Turn on **Use hotkeys in any app** in **Settings › Calls › Global hotkeys** (default off) to control calls in the background via Carbon `RegisterEventHotKey`, which works without Accessibility or Input Monitoring permissions.

| Action | Default | Behavior |
|---|---|---|
| **Answer** | `⌃⌥A` | Answers the longest-ringing call, holding any active call. |
| **Hang up** | `⌃⌥H` | Ends the active call or conference, or declines the oldest ringing call. |
| **Mute** | `⌃⌥M` | Toggles mute on the active call or all conference legs. |

Click a field and press a shortcut with `⌘`, `⌃`, or `⌥` (`Esc` cancels, `Delete` clears); duplicates, MacroSIP menu shortcuts, and reserved macOS keys are refused. Pick unused combinations, as macOS does not warn when another app shares the same hotkey.
