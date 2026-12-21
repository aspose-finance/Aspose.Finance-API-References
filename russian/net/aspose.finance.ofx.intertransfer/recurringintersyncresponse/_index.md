---
title: "RecurringInterSyncResponse"
second_title: "Aspose.Finance для .NET справочник API"
description: "Класс ответа синхронизации периодической межбанковской транзакции."
type: docs
weight: 2570
url: /ru/net/aspose.finance.ofx.intertransfer/recurringintersyncresponse/
---
## RecurringInterSyncResponse class

Класс ответа синхронизации периодической межбанковской транзакции.

```csharp
public class RecurringInterSyncResponse : AbstractSyncResponse
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [RecurringInterSyncResponse](recurringintersyncresponse)() | Инициализирует новый экземпляр класса [`RecurringInterSyncResponse`](../recurringintersyncresponse). |

## Свойства

| Имя | Описание |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.intertransfer/recurringintersyncresponse/accountfrom) { get; set; } | Получает или задает источник [`BankAccount`](../../aspose.finance.ofx/bankaccount) или [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) или [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Да, если токен в запросе синхронизации старше самого раннего элемента в таблице истории сервера. В этом случае некоторые ответы были потеряны. Нет, если токен в запросе синхронизации новее или совпадает с токеном в таблице истории сервера. |
| [OfxExtension](../../aspose.finance.ofx.intertransfer/recurringintersyncresponse/ofxextension) { get; set; } | Получает или задает [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [RecurringInterTransactionResponses](../../aspose.finance.ofx.intertransfer/recurringintersyncresponse/recurringintertransactionresponses) { get; set; } | Получает или задает коллекцию [`RecurringInterTransactionResponse`](../recurringintertransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Получает или задает новый токен синхронизации. |

### См. также

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.InterTransfer](../../aspose.finance.ofx.intertransfer)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
