# Asterisk и FreePBX: SMS через chan_dongle

> **Примечание.** Рецепт составлен по документации Asterisk и `chan_dongle` и не проверялся на живой АТС. При отладке следите за консолью (`asterisk -rvvv`).

## Как проходит сообщение

1. Входящая SMS запускает диалплан в контексте из `context=` файла `dongle.conf` на экстеншене `sms` (отправитель — `CALLERID(num)`, текст — `${SMS}`), а `MessageSend` передаёт её как SIP `MESSAGE` на зарегистрированный `Contact` PJSIP-эндпоинта MacroSIP.
2. Ответный `MESSAGE` из MacroSIP попадает в `message_context` эндпоинта и уходит на внутренний номер либо в модем через `DongleSendSMS`. Без `message_context` запрос попадает в голосовой контекст и отклоняется (**Не отправлено** с кодом SIP).

В FreePBX правила добавляются в `/etc/asterisk/extensions_custom.conf` и `/etc/asterisk/pjsip.endpoint_custom_post.conf`, затем выполняется `fwconsole reload`.

## Конфигурация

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

Замените `1001`, `dongle0` и шаблоны номеров на свои.

## Ограничения

- Включите **Текстовые сообщения (SIP MESSAGE)** в **Настройках › Основные › Сообщения** ([[Сообщения]]). Статус **Отправлено** подтверждает только приём сообщения АТС, а не доставку через модем и оператора.
- Передаётся только простой текст до **2800 байт** UTF-8 без склейки длинных SMS (части приходят отдельно). При нескольких регистрациях одного внутреннего номера доставка `MESSAGE` зависит от настроек AOR и версии Asterisk.

См. также [[Сообщения]] и [[Решение-проблем]].

Другие страницы: [[Главная]] · [[Home]] (English)
