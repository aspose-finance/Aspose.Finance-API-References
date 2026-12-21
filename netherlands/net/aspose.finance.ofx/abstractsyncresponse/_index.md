---
title: "AbstractSyncResponse"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Abstracte basisklasse van synchronisatieresponsgerelateerde klassen"
type: docs
weight: 110
url: /nl/net/aspose.finance.ofx/abstractsyncresponse/
---
## AbstractSyncResponse class

Abstracte basisklasse van synchronisatieresponsgerelateerde klassen

```csharp
public class AbstractSyncResponse : AbstractResponse
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja als het token in het synchronisatieverzoek ouder is dan de vroegste invoer in de historietabel van de server. In dit geval zijn sommige reacties verloren gegaan. Nee als het token in het synchronisatieverzoek nieuwer is dan of overeenkomt met een token in de historietabel van de server. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Haalt op of stelt het nieuwe synchronisatietoken in. |

### Zie ook

* class [AbstractResponse](../abstractresponse)
* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
