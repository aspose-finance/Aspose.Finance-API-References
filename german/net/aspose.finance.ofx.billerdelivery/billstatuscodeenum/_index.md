---
title: "BillStatusCodeEnum"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Bill status code enum."
type: docs
weight: 1470
url: /de/net/aspose.finance.ofx.billerdelivery/billstatuscodeenum/
---
## BillStatusCodeEnum enumeration

Bill status code enum.

```csharp
public enum BillStatusCodeEnum
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| WITHDRAWN | `0` | Der Rechnungssteller oder Herausgeber möchte diese Rechnung nicht mehr angezeigt bekommen. |
| UNDELIVERABLE | `1` | Versuche, diese Rechnung zeitnah an den Verbraucher zuzustellen, sind fehlgeschlagen. Dieser Status wird beim Präsentieren einer Rechnung an einen Verbraucher normalerweise nicht verwendet. Benachrichtigungen, die diesen Status nutzen, decken jedoch viele nützliche Fälle ab. |
| NEW | `2` | Der Server hat die Rechnung weder an den Client noch an den Client-Proxy gesendet. Dies ist der anfängliche Statuscode einer Rechnung. |
| DELIVERED | `3` | Der Server hat die Rechnung entweder an einen Client oder an einen Client-Proxy gesendet. |
| VIEWED | `4` | Der Kunde hat die Rechnung gesehen. Impliziert den vorherigen Status GELIEFERT. |
| RETIRED | `5` | Der Kunde möchte diese Rechnung nicht mehr sehen. Impliziert den vorherigen Status GELIEFERT. |

### Siehe auch

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
