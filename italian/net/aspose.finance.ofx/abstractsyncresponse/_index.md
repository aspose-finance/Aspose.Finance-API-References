---
title: "AbstractSyncResponse"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Classe base astratta di classi relative alle risposte di sincronizzazione"
type: docs
weight: 110
url: /it/net/aspose.finance.ofx/abstractsyncresponse/
---
## AbstractSyncResponse class

Classe base astratta di classi relative alle risposte di sincronizzazione

```csharp
public class AbstractSyncResponse : AbstractResponse
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Sì se il token nella richiesta di sincronizzazione è più vecchio della prima voce nella tabella della cronologia del server. In questo caso, alcune risposte sono state perse. No se il token nella richiesta di sincronizzazione è più recente o corrisponde a un token nella tabella della cronologia del server. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Ottiene o imposta il nuovo token di sincronizzazione. |

### Vedi anche

* class [AbstractResponse](../abstractresponse)
* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
