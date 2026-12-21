---
title: "AccountSyncResponse"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Classe di risposta di sincronizzazione dell'attivazione del servizio."
type: docs
weight: 5540
url: /it/net/aspose.finance.ofx.signup/accountsyncresponse/
---
## AccountSyncResponse class

Classe di risposta di sincronizzazione dell'attivazione del servizio.

```csharp
public class AccountSyncResponse : AbstractSyncResponse
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [AccountSyncResponse](accountsyncresponse)() | Inizializza una nuova istanza della classe [`AccountSyncResponse`](../accountsyncresponse). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [AccountTransactionResponses](../../aspose.finance.ofx.signup/accountsyncresponse/accounttransactionresponses) { get; set; } | Ottiene o imposta la collezione di [`AccountTransactionResponse`](../accounttransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Sì se il token nella richiesta di sincronizzazione è più vecchio della prima voce nella tabella della cronologia del server. In questo caso, alcune risposte sono state perse. No se il token nella richiesta di sincronizzazione è più recente o corrisponde a un token nella tabella della cronologia del server. |
| [OfxExtension](../../aspose.finance.ofx.signup/accountsyncresponse/ofxextension) { get; set; } | Ottiene o imposta il [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Ottiene o imposta il nuovo token di sincronizzazione. |

### Vedi anche

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Signup](../../aspose.finance.ofx.signup)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
