---
title: "BillStatusCodeEnum"
second_title: "Aspose.Finance для .NET справочник API"
description: "Перечисление кода статуса счета."
type: docs
weight: 1470
url: /ru/net/aspose.finance.ofx.billerdelivery/billstatuscodeenum/
---
## BillStatusCodeEnum enumeration

Перечисление кода статуса счета.

```csharp
public enum BillStatusCodeEnum
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| WITHDRAWN | `0` | Плательщик или издатель больше не желает, чтобы этот счет отображался. |
| UNDELIVERABLE | `1` | Попытки доставить этот счет потребителю в срок не удались. Этот статус обычно не используется при представлении счета потребителю. Однако уведомления с этим статусом охватывают многие полезные случаи. |
| NEW | `2` | Сервер не отправил счет ни клиенту, ни прокси‑клиенту. Это начальный код статуса счета. |
| DELIVERED | `3` | Сервер отправил счет либо клиенту, либо прокси‑клиенту. |
| VIEWED | `4` | Клиент увидел счет. Означает предыдущий статус DELIVERED. |
| RETIRED | `5` | Клиент больше не желает видеть этот счет. Означает предыдущий статус DELIVERED. |

### См. также

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
