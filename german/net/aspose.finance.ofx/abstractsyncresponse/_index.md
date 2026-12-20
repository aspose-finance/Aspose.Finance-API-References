---
title: "AbstractSyncResponse"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Abstrakte Basisklasse für synchronisationsantwortbezogene Klassen"
type: docs
weight: 110
url: /de/net/aspose.finance.ofx/abstractsyncresponse/
---
## AbstractSyncResponse class

Abstrakte Basisklasse für synchronisationsantwortbezogene Klassen

```csharp
public class AbstractSyncResponse : AbstractResponse
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja, wenn das Token in der Synchronisationsanfrage älter ist als der früheste Eintrag in der Historientabelle des Servers. In diesem Fall wurden einige Antworten verloren. Nein, wenn das Token in der Synchronisationsanfrage neuer ist oder mit einem Token in der Historientabelle des Servers übereinstimmt. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Liest oder setzt das neue Synchronisationstoken. |

### Siehe auch

* class [AbstractResponse](../abstractresponse)
* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
