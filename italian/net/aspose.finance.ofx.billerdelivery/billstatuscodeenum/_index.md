---
title: "BillStatusCodeEnum"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Enum dei codici di stato della fattura."
type: docs
weight: 1470
url: /it/net/aspose.finance.ofx.billerdelivery/billstatuscodeenum/
---
## BillStatusCodeEnum enumeration

Enum dei codici di stato della fattura.

```csharp
public enum BillStatusCodeEnum
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| WITHDRAWN | `0` | Il fatturatore o editore non desidera più che questa fattura venga visualizzata. |
| UNDELIVERABLE | `1` | I tentativi di consegnare questa fattura al consumatore in modo tempestivo sono falliti. Questo stato non è generalmente usato quando si presenta una fattura a un consumatore. Tuttavia, le notifiche che utilizzano questo stato coprono molti casi utili. |
| NEW | `2` | Il server non ha inviato la fattura né al client né al proxy client. Questo è il codice di stato iniziale di una fattura. |
| DELIVERED | `3` | Il server ha inviato la fattura a un client o al proxy client. |
| VIEWED | `4` | Il cliente ha visto la fattura. Implica lo stato precedente di DELIVERED. |
| RETIRED | `5` | Il cliente non desidera più vedere questa fattura. Implica lo stato precedente di DELIVERED. |

### Vedi anche

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
