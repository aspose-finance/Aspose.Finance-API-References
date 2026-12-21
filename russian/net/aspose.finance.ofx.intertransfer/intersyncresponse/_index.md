---
title: "InterSyncResponse"
second_title: "Aspose.Finance для .NET справочник API"
description: "Класс ответа синхронизации межбанковской транзакции."
type: docs
weight: 2470
url: /ru/net/aspose.finance.ofx.intertransfer/intersyncresponse/
---
## InterSyncResponse class

Класс ответа синхронизации межбанковской транзакции.

```csharp
public class InterSyncResponse : AbstractSyncResponse
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [InterSyncResponse](intersyncresponse)() | Инициализирует новый экземпляр класса [`InterSyncResponse`](../intersyncresponse). |

## Свойства

| Имя | Описание |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.intertransfer/intersyncresponse/accountfrom) { get; set; } | Получает или задает источник [`BankAccount`](../../aspose.finance.ofx/bankaccount) или [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) или [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [InterTransactionResponses](../../aspose.finance.ofx.intertransfer/intersyncresponse/intertransactionresponses) { get; set; } | Получает или задает коллекцию [`InterTransactionResponse`](../intertransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Да, если токен в запросе синхронизации старше самого раннего элемента в таблице истории сервера. В этом случае некоторые ответы были потеряны. Нет, если токен в запросе синхронизации новее или совпадает с токеном в таблице истории сервера. |
| [OfxExtension](../../aspose.finance.ofx.intertransfer/intersyncresponse/ofxextension) { get; set; } | Получает или задает [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Получает или задает новый токен синхронизации. |

### См. также

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.InterTransfer](../../aspose.finance.ofx.intertransfer)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
