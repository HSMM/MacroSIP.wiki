# Asterisk and FreePBX: SMS through chan_dongle

> **Note.** This recipe is based on the Asterisk and `chan_dongle` documentation and has not been tested on a live PBX. Watch the Asterisk console (`asterisk -rvvv`) while testing.

## Message flow

1. An incoming SMS runs extension `sms` in the dialplan context defined by `context=` in `dongle.conf` (sender in `CALLERID(num)`, text in `${SMS}`). `MessageSend` forwards it as a SIP `MESSAGE` to the registered `Contact` of MacroSIP's PJSIP endpoint.
2. Replies from MacroSIP enter the endpoint's `message_context` and route either to another internal extension or out through the modem via `DongleSendSMS`. Without `message_context`, requests fall into the voice context and fail (**Not sent** with a SIP error code).

In FreePBX, add these rules to `/etc/asterisk/extensions_custom.conf` and `/etc/asterisk/pjsip.endpoint_custom_post.conf`, then run `fwconsole reload`.

## Configuration

```
; extensions_custom.conf
; incoming SMS from the modem -> extension 1001
[from-dongle-sms]            ; the same name as context= in dongle.conf
exten => sms,1,NoOp(SMS from ${CALLERID(num)}: ${SMS})
 same => n,Set(MESSAGE(body)=${SMS})
 same => n,MessageSend(pjsip:1001,${CALLERID(num)})
 same => n,Hangup()

; messages from MacroSIP: to other extensions, or out through the modem
[messages]
exten => _XXXX,1,MessageSend(pjsip:${EXTEN},${MESSAGE(from)})
 same => n,Hangup()
exten => _+X.,1,DongleSendSMS(dongle0,${EXTEN},${MESSAGE(body)})
 same => n,Hangup()
```

```
; pjsip.endpoint_custom_post.conf
[1001](+)
message_context=messages
```

Replace `1001`, `dongle0`, and the number patterns with your own.

## Limits

- Turn on **Text messages (SIP MESSAGE)** in **Settings › General › Messages** ([[Messages]]). **Sent** confirms PBX acceptance only; handset delivery depends on the modem and carrier.
- Messages support plain text up to **2800 bytes** of UTF-8 without multipart SMS concatenation (segments arrive separately). When multiple devices register one extension, `MESSAGE` delivery depends on your Asterisk version and AOR settings.

See also [[Messages]] and [[Troubleshooting]].

Other pages: [[Home]] · [[Главная]] (Русский)
