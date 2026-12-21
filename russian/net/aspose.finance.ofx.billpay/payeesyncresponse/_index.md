---
title: "PayeeSyncResponse"
second_title: "Aspose.Finance для .NET справочник API"
description: "Класс ответа на синхронизацию списка payee."
type: docs
weight: 1020
url: /ru/net/aspose.finance.ofx.billpay/payeesyncresponse/
---
## PayeeSyncResponse class

Класс ответа на синхронизацию списка payee.

```csharp
public class PayeeSyncResponse : AbstractSyncResponse
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PayeeSyncResponse](payeesyncresponse)() | Инициализирует новый экземпляр класса [`PayeeSyncResponse`](../payeesyncresponse). |

## Свойства

| Имя | Описание |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Да, если токен в запросе синхронизации старше самого раннего элемента в таблице истории сервера. В этом случае некоторые ответы были потеряны. Нет, если токен в запросе синхронизации новее или совпадает с токеном в таблице истории сервера. |
| [OfxExtension](../../aspose.finance.ofx.billpay/payeesyncresponse/ofxextension) { get; set; } | Получает или задает [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [PayeeTransactionResponses](../../aspose.finance.ofx.billpay/payeesyncresponse/payeetransactionresponses) { get; set; } | Получает или задает коллекцию [`PayeeTransactionResponse`](../payeetransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Получает или задает новый токен синхронизации. |

### См. также

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
