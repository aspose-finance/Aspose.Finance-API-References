---
title: "BillStatusCodeEnum"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Factuurstatuscode enum."
type: docs
weight: 1470
url: /nl/net/aspose.finance.ofx.billerdelivery/billstatuscodeenum/
---
## BillStatusCodeEnum enumeration

Factuurstatuscode enum.

```csharp
public enum BillStatusCodeEnum
```

### Values

| Naam | Value | Beschrijving |
| --- | --- | --- |
| WITHDRAWN | `0` | De facturist of uitgever wil deze factuur niet langer weergegeven zien worden. |
| UNDELIVERABLE | `1` | Pogingen om deze factuur tijdig aan de consument te leveren zijn mislukt. Deze status wordt over het algemeen niet gebruikt bij het presenteren van een factuur aan een consument. Echter, meldingen die deze status gebruiken, dekken vele nuttige gevallen. |
| NEW | `2` | De server heeft de factuur niet naar de client of clientproxy verzonden. Dit is de initiële statuscode van een factuur. |
| DELIVERED | `3` | De server heeft de factuur naar een client of clientproxy verzonden. |
| VIEWED | `4` | De klant heeft de factuur gezien. Impliceert de vorige status van GELEVERD. |
| RETIRED | `5` | De klant wil deze factuur niet langer zien. Impliceert de vorige status van GELEVERD. |

### Zie ook

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
