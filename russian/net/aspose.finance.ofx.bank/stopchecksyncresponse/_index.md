---
title: "StopCheckSyncResponse"
second_title: "Aspose.Finance для .NET справочник API"
description: "Класс ответа синхронизации проверки остановки."
type: docs
weight: 750
url: /ru/net/aspose.finance.ofx.bank/stopchecksyncresponse/
---
## StopCheckSyncResponse class

Класс ответа синхронизации проверки остановки.

```csharp
public class StopCheckSyncResponse : AbstractSyncResponse
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [StopCheckSyncResponse](stopchecksyncresponse)() | Инициализирует новый экземпляр класса [`StopCheckSyncResponse`](../stopchecksyncresponse). |

## Свойства

| Имя | Описание |
| --- | --- |
| [BankAccountFrom](../../aspose.finance.ofx.bank/stopchecksyncresponse/bankaccountfrom) { get; set; } | Получает или задает отправителя [`BankAccount`](../../aspose.finance.ofx/bankaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Да, если токен в запросе синхронизации старше самого раннего элемента в таблице истории сервера. В этом случае некоторые ответы были потеряны. Нет, если токен в запросе синхронизации новее или совпадает с токеном в таблице истории сервера. |
| [OfxExtension](../../aspose.finance.ofx.bank/stopchecksyncresponse/ofxextension) { get; set; } | Получает или задает [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [StopCheckTransactionResponses](../../aspose.finance.ofx.bank/stopchecksyncresponse/stopchecktransactionresponses) { get; set; } | Получает или задает коллекцию [`StopCheckTransactionResponse`](../stopchecktransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Получает или задает новый токен синхронизации. |

### См. также

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
