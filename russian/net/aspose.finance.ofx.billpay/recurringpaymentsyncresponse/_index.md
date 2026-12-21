---
title: "RecurringPaymentSyncResponse"
second_title: "Aspose.Finance для .NET справочник API"
description: "Класс ответа синхронизации повторяющегося платежа."
type: docs
weight: 1350
url: /ru/net/aspose.finance.ofx.billpay/recurringpaymentsyncresponse/
---
## RecurringPaymentSyncResponse class

Класс ответа синхронизации повторяющегося платежа.

```csharp
public class RecurringPaymentSyncResponse : AbstractSyncResponse
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [RecurringPaymentSyncResponse](recurringpaymentsyncresponse)() | Инициализирует новый экземпляр класса [`RecurringPaymentSyncResponse`](../recurringpaymentsyncresponse). |

## Свойства

| Имя | Описание |
| --- | --- |
| [BankAccountFrom](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/bankaccountfrom) { get; set; } | Получает или задает отправителя [`BankAccount`](../../aspose.finance.ofx/bankaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Да, если токен в запросе синхронизации старше самого раннего элемента в таблице истории сервера. В этом случае некоторые ответы были потеряны. Нет, если токен в запросе синхронизации новее или совпадает с токеном в таблице истории сервера. |
| [OfxExtension](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/ofxextension) { get; set; } | Получает или задает [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [RecurringPaymentTransactionResponses](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/recurringpaymenttransactionresponses) { get; set; } | Получает или задает коллекцию [`RecurringPaymentTransactionResponse`](../recurringpaymenttransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Получает или задает новый токен синхронизации. |

### См. также

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
