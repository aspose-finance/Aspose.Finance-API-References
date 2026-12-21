---
title: "BillStatusCodeEnum"
second_title: "Aspose.Finance för .NET API-referens"
description: "Enum för fakturastatuskod."
type: docs
weight: 1470
url: /sv/net/aspose.finance.ofx.billerdelivery/billstatuscodeenum/
---
## BillStatusCodeEnum enumeration

Enum för fakturastatuskod.

```csharp
public enum BillStatusCodeEnum
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| WITHDRAWN | `0` | Fakturautgivaren eller publiceraren vill inte längre att denna faktura ska visas. |
| UNDELIVERABLE | `1` | Försök att leverera denna faktura till konsumenten i tid har misslyckats. Denna status används normalt inte när en faktura presenteras för en konsument. Däremot täcker aviseringar som använder denna status många användbara fall. |
| NEW | `2` | Servern har inte skickat fakturan till vare sig klienten eller klientproxyn. Detta är fakturans initiala statuskod. |
| DELIVERED | `3` | Servern har skickat fakturan till antingen en klient eller en klientproxy. |
| VIEWED | `4` | Kunden har sett fakturan. Indikerar föregående status som DELIVERED. |
| RETIRED | `5` | Kunden vill inte längre se denna faktura. Indikerar föregående status som DELIVERED. |

### Se även

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
