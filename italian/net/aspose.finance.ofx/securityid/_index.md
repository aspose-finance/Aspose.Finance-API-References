---
title: "SecurityId"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Le titoli devono essere identificati in modo coerente per consentire alle applicazioni client di preparare report di investimento accurati su tutti i conti di investimento dell'utente, anche presso più istituti finanziari. Al momento né il nome di un titolo né il suo simbolo sono standardizzati. Pertanto OFX utilizza i numeri CUSIP, un identificatore alfanumerico unico di 9 cifre, per identificare i titoli. I numeri CUSIP sono disponibili per la stragrande maggioranza dei titoli negoziati oggi, inclusi quelli senza simboli come le obbligazioni. Per un titolo che non dispone di un CUSIP, un'istituzione finanziaria deve seguire la procedura standard di assegnare un CUSIP utilizzando sé stessa come emittente per evitare conflitti con altri CUSIP."
type: docs
weight: 5230
url: /it/net/aspose.finance.ofx/securityid/
---
## SecurityId class

Le attività devono essere identificate in modo coerente per consentire alle applicazioni client di preparare report di investimento accurati su tutti gli account di investimento degli utenti, anche presso più istituzioni finanziarie. Al momento, né il nome di un'attività né il suo simbolo sono standardizzati. Pertanto, OFX utilizza i numeri CUSIP (un identificatore alfanumerico unico a 9 cifre) per identificare le attività. I numeri CUSIP sono disponibili per la stragrande maggioranza delle attività negoziate oggi, inclusi quelli senza simboli come le obbligazioni. Per un'attività che non dispone di un CUSIP, un'istituzione finanziaria deve seguire la procedura standard di assegnare un CUSIP utilizzando sé stessa come emittente per evitare conflitti con altri CUSIP.

```csharp
public class SecurityId
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [SecurityId](securityid)() | Inizializza una nuova istanza della classe [`SecurityId`](../securityid). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [UniqueId](../../aspose.finance.ofx/securityid/uniqueid) { get; set; } | Ottiene o imposta l'identificatore univoco per il titolo. CUSIP per gli istituti finanziari statunitensi. |
| [UniqueIdType](../../aspose.finance.ofx/securityid/uniqueidtype) { get; set; } | Ottiene o imposta il nome dello standard utilizzato per identificare il titolo, ad es. “CUSIP” per gli istituti finanziari negli Stati Uniti. |

### Vedi anche

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
