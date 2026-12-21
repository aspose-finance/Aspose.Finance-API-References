---
title: "PendingTransaction"
second_title: "Aspose.Finance для .NET справочник API"
description: "Этот класс описывает одну отложенную транзакцию. Он определяет тип транзакции и дату её инициирования. Класс также может предоставлять дополнительную информацию, помогающую клиенту распознать транзакцию, номер чека, имя получателя и примечание."
type: docs
weight: 4270
url: /ru/net/aspose.finance.ofx/pendingtransaction/
---
## PendingTransaction class

Этот класс описывает одну ожидающую транзакцию. Он определяет тип транзакции и дату её инициирования. Класс также может предоставлять дополнительную информацию, помогающую клиенту распознать транзакцию: номер чека, имя получателя и примечание.

```csharp
public class PendingTransaction
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PendingTransaction](pendingtransaction)() | Инициализирует новый экземпляр класса [`PendingTransaction`](../pendingtransaction). |

## Свойства

| Имя | Описание |
| --- | --- |
| [Currency](../../aspose.finance.ofx/pendingtransaction/currency) { get; set; } | Получает или задает [`Currency`](./currency). |
| [ExpireDate](../../aspose.finance.ofx/pendingtransaction/expiredate) { get; set; } | Получает или задает дату, когда удержание по этой транзакции истечет. Действительно только для TransactionType, равного HOLD. |
| [ExtendedName](../../aspose.finance.ofx/pendingtransaction/extendedname) { get; set; } | Получает или задает расширенное имя получателя или описание транзакции. |
| [ImageDatas](../../aspose.finance.ofx/pendingtransaction/imagedatas) { get; set; } | Получает или задает коллекцию [`ImageData`](../imagedata). |
| [Memo](../../aspose.finance.ofx/pendingtransaction/memo) { get; set; } | Получает или задает дополнительную информацию |
| [Name](../../aspose.finance.ofx/pendingtransaction/name) { get; set; } | Получает или задает имя получателя или описание транзакции. |
| [OriginCurrency](../../aspose.finance.ofx/pendingtransaction/origincurrency) { get; set; } | Получает или задает исходную [`Currency`](./currency). |
| [ReferenceNumber](../../aspose.finance.ofx/pendingtransaction/referencenumber) { get; set; } | Получает или задает номер ссылки, если он есть, для транзакции. |
| [TransactionAmount](../../aspose.finance.ofx/pendingtransaction/transactionamount) { get; set; } | Получает или задает сумму транзакции. |
| [TransactionDate](../../aspose.finance.ofx/pendingtransaction/transactiondate) { get; set; } | Получает или задает дату, когда была инициирована транзакция. |
| [TransactionType](../../aspose.finance.ofx/pendingtransaction/transactiontype) { get; set; } | Получает или задает тип транзакции. |

### См. также

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
