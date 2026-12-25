# Audio

Audio configuration spans **Settings › Audio**, **Settings › Codecs**, and **Settings › Network**. Most changes apply immediately, including mid-call; toggling echo cancellation or changing the STUN server, local SIP port, RTP port range, or DNS requires an engine restart.

## Devices

Set **Microphone**, **Speaker**, and **Ringtone device** independently (so calls ring on speakers while voice uses a headset). **System default** follows macOS Sound settings; manually selected devices are remembered by name, fall back to system default while unplugged, and restore on reconnect.

The microphone opens only during calls. While macOS microphone permission is undetermined, incoming ringtones, **Play**, sound events, and **Test** use output-only playback (`ToneOutput`): incoming calls ring immediately and stop cleanly on `CANCEL` without prompting, and macOS requests access only when answering or dialing.

### Headset auto-switch

With **Switch to a headset when it is connected** on (default), newly connected devices with both input and output (USB/Bluetooth headsets, AirPods) become the call mic and speaker until unplugged, leaving **Ringtone device** unchanged. Pre-connected headsets are ignored, and manual device selection stops auto-switching.

### Headset buttons

**Headset buttons** (default on) links calls and LEDs (off-hook, ring, mute) to USB headsets, speakerphones, and docks with USB HID telephony controls; turning it off releases the device.

| HID control | Action |
|---|---|
| Hook | Answers (holding any active call) or hangs up; a long answer press will not drop the call. |
| Flash | Answers a waiting call or swaps a held call. |
| Hold | Holds or resumes the call. |
| Mute | Toggles mute in sync with **Mute** on the call panel. |
| Redial | Redials the last outgoing number when idle. |

macOS handles Bluetooth HFP buttons directly; 3.5 mm jacks and keyboard media keys send no HID telephony events. Devices exposing call buttons under HID Consumer Control trigger a one-time macOS **Input Monitoring** prompt (MacroSIP reads telephony buttons only; denial disables buttons on that device alone and logs `headset buttons: cannot open …`, [[Troubleshooting]]).

## Ringtone and hold music

In **Ringtone**, pick **Classic**, **Digital**, **Soft**, or **Custom file…** (WAV, AIFF, M4A, MP3 — converted once to 16-bit PCM WAV and cached) and set **Volume**; **Play** previews on **Ringtone device**. Call waiting uses a brief tone in the call speaker instead ([[Calls]]).

In **Hold music**, set **Source** to **Built-in** (default loop), **Custom file…** (any macOS audio format), or **Off** (silence). Changes apply live to held calls; only the held party hears it, keeping it out of your speaker and recordings (many PBXs substitute server music on hold, [[Troubleshooting]]). Unreadable files keep the prior choice and show `"The file could not be used: …"`.

## Sound events and audio test

**Sound events** (all off by default) play locally on the call speaker outside the line and recordings: **Call connected and ended** sounds for established calls only (skipping missed calls and hold resumes), **Dial pad key presses** plays DTMF when idle (`+` is silent), and **New voicemail** beeps when new MWI count grows ([[Incoming calls]]). **Registration error and lost network** is throttled to once per 10 s; **New message** (shown when messaging is on, [[Messages]]) is throttled to once per 2 s and muted in Do Not Disturb.

In **Audio test**, **Test** plays a 2 s `660/880 Hz` tone on the call speaker (or system default if unplugged) outside calls and recordings; meters beside **Test** and **Microphone** show live input while the audio device is open.

## Echo cancellation and voice processing

**Echo cancellation** is on by default (turn off only for headsets with hardware EC). When both input and output are **System default**, audio uses Apple's `VoiceProcessingIO` (with noise suppression and AGC); manual mic or speaker selection switches to software WebRTC echo cancellation.

## Codecs

**Settings › Codecs** sets SDP preference order (drag or **Move up** / **Move down**; at least one must remain enabled). Fresh installs enable Opus, G.722, PCMU, and PCMA; **Restore Defaults** enables Opus, G.722, and PCMU. Wideband codecs require PBX support; G.729 is omitted.

| Codec | Fresh install | Sample rate | Bitrate |
|---|---|---|---|
| Opus | on | 48 kHz | 6–510 kbit/s |
| G.722 | on | 16 kHz | 64 kbit/s |
| PCMU (G.711 µ-law) | on | 8 kHz | 64 kbit/s |
| PCMA (G.711 A-law) | on | 8 kHz | 64 kbit/s |
| G.722.1 (Siren 7), G.722.1C (Siren 14) | off | 16 / 32 kHz | 16–32 / 24–48 kbit/s |
| GSM | off | 8 kHz | 13 kbit/s |
| iLBC | off | 8 kHz | 13–15 kbit/s |
| Speex 8 / 16 / 32 kHz | off | 8 / 16 / 32 kHz | 2–44 kbit/s |

**Opus** toggles apply live to new and renegotiated streams:
- **Packet-loss correction (FEC)** (on) — repairs packet loss with minor bitrate overhead on Wi-Fi/mobile links.
- **Silence suppression (DTX)** (off) — cuts pause bandwidth on slow links, though it can clip word starts.

## Troubleshooting one-way audio

One-way audio usually stems from NAT/firewall blocking incoming RTP or an inactive microphone.

1. Allow MacroSIP in **System Settings › Privacy & Security › Microphone** (ad-hoc updates re-prompt on the first call, [[Installation]]) and verify levels in **Settings › Audio**; pick the mic explicitly if **System default** points elsewhere.
2. Behind NAT with a public PBX, check **STUN server** (default `stun.l.google.com:19302`) and enable **Use ICE** (default off) in **Settings › Network**, keeping **Use rport** on. Private IPv4 servers (`10.x`, `172.16–31.x`, `192.168.x`, `100.64–127.x` on LAN/VPN) and IPv6 accounts bypass STUN automatically ([[Accounts]]).
3. Allow UDP on **Local SIP port** (default `0`, random port) and RTP **Port range** (`4000–4999`, two ports per call).
4. Across VPNs or interface switches, MacroSIP re-registers and sends `re-INVITE`; if NAT bindings expire early, lower **Keep-alive interval** (default `15` s). See [[Accounts]] and [[Settings]].

Red bars and **Poor connection** indicate loss or jitter rather than NAT blocking ([[Calls]]); check RTP addresses in the log ([[Troubleshooting]]).
