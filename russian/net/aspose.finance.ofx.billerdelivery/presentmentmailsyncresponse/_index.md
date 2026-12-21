---
title: "PresentmentMailSyncResponse"
second_title: "Aspose.Finance для .NET справочник API"
description: "Класс ответа синхронизации почтового представления счета."
type: docs
weight: 1760
url: /ru/net/aspose.finance.ofx.billerdelivery/presentmentmailsyncresponse/
---
## PresentmentMailSyncResponse class

Класс ответа синхронизации почтового представления счета.

```csharp
public class PresentmentMailSyncResponse : AbstractSyncResponse
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PresentmentMailSyncResponse](presentmentmailsyncresponse)() | Инициализирует новый экземпляр класса [`PresentmentMailSyncResponse`](../presentmentmailsyncresponse). |

## Свойства

| Имя | Описание |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Да, если токен в запросе синхронизации старше самого раннего элемента в таблице истории сервера. В этом случае некоторые ответы были потеряны. Нет, если токен в запросе синхронизации новее или совпадает с токеном в таблице истории сервера. |
| [OfxExtension](../../aspose.finance.ofx.billerdelivery/presentmentmailsyncresponse/ofxextension) { get; set; } | Получает или задает [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [PresentmentAccountFrom](../../aspose.finance.ofx.billerdelivery/presentmentmailsyncresponse/presentmentaccountfrom) { get; set; } | Получает или задает источник [`PresentmentAccount`](../../aspose.finance.ofx/presentmentaccount). |
| [PresentmentMailTransactionResponses](../../aspose.finance.ofx.billerdelivery/presentmentmailsyncresponse/presentmentmailtransactionresponses) { get; set; } | Получает или задает коллекцию [`PresentmentMailTransactionResponse`](../presentmentmailtransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Получает или задает новый токен синхронизации. |

### См. также

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
