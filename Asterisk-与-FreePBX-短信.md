# Asterisk 与 FreePBX：通过 chan_dongle 收发短信

> **说明。**本方案依据 Asterisk 和 `chan_dongle` 文档编写，尚未在真实 PBX 上实测。测试时请留意 Asterisk 控制台（`asterisk -rvvv`）。

## 消息流向

1. 收到短信时，在 `dongle.conf` 的 `context=` 所指上下文中执行 `sms` 分机（发送方为 `CALLERID(num)`，正文为 `${SMS}`）。`MessageSend` 将其作为 SIP `MESSAGE` 转发至 MacroSIP 对应 PJSIP endpoint 的注册 `Contact`。
2. 来自 MacroSIP 的回复进入该 endpoint 的 `message_context`，转至其他分机或通过 `DongleSendSMS` 经调制解调器发出。缺少 `message_context` 时请求会落入语音上下文并失败（显示**未发送**及 SIP 状态码）。

在 FreePBX 中，将以下规则写入 `/etc/asterisk/extensions_custom.conf` 和 `/etc/asterisk/pjsip.endpoint_custom_post.conf`，然后执行 `fwconsole reload`。

## 配置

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

请将 `1001`、`dongle0` 和号码模式替换为您的实际值。

## 限制

- 请先在**设置 › 通用 › 消息**中开启**文字消息 (SIP MESSAGE)**（[[消息]]）。**已发送**仅确认 PBX 已接受，手机送达取决于调制解调器与运营商。
- 仅支持最长 **2800 字节** UTF-8 纯文本，不支持长短信合并（分段分别到达）。同一分机在多台设备注册时，`MESSAGE` 的投递取决于 Asterisk 版本与 AOR 设置。

另见[[消息]]和[[故障排除]]。

其他页面：[[首页]] · [[Home]] (English)
