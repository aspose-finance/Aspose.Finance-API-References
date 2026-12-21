---
title: "AbstractSyncResponse"
second_title: "Aspose.Finance для .NET справочник API"
description: "Абстрактный базовый класс классов, связанных с ответами синхронизации"
type: docs
weight: 110
url: /ru/net/aspose.finance.ofx/abstractsyncresponse/
---
## AbstractSyncResponse class

Абстрактный базовый класс классов, связанных с ответами синхронизации

```csharp
public class AbstractSyncResponse : AbstractResponse
```

## Свойства

| Имя | Описание |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Да, если токен в запросе синхронизации старше самого раннего элемента в таблице истории сервера. В этом случае некоторые ответы были потеряны. Нет, если токен в запросе синхронизации новее или совпадает с токеном в таблице истории сервера. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Получает или задает новый токен синхронизации. |

### См. также

* class [AbstractResponse](../abstractresponse)
* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
