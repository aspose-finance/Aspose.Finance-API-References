---
title: "PaymentMailSyncResponse"
second_title: "Aspose.Finance для .NET справочник API"
description: "Класс ответа синхронизации почты платежа."
type: docs
weight: 1150
url: /ru/net/aspose.finance.ofx.billpay/paymentmailsyncresponse/
---
## PaymentMailSyncResponse class

Класс ответа синхронизации почты платежа.

```csharp
public class PaymentMailSyncResponse : AbstractSyncResponse
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PaymentMailSyncResponse](paymentmailsyncresponse)() | Инициализирует новый экземпляр класса [`PaymentMailSyncResponse`](../paymentmailsyncresponse). |

## Свойства

| Имя | Описание |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Да, если токен в запросе синхронизации старше самого раннего элемента в таблице истории сервера. В этом случае некоторые ответы были потеряны. Нет, если токен в запросе синхронизации новее или совпадает с токеном в таблице истории сервера. |
| [OfxExtension](../../aspose.finance.ofx.billpay/paymentmailsyncresponse/ofxextension) { get; set; } | Получает или задает [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [PaymentMailTransactionResponses](../../aspose.finance.ofx.billpay/paymentmailsyncresponse/paymentmailtransactionresponses) { get; set; } | Получает или задает коллекцию [`PaymentMailTransactionResponse`](../paymentmailtransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Получает или задает новый токен синхронизации. |

### См. также

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
