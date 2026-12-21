---
title: "PresentmentMailSyncResponse"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Classe di risposta di sincronizzazione della posta di presentazione fattura."
type: docs
weight: 1760
url: /it/net/aspose.finance.ofx.billerdelivery/presentmentmailsyncresponse/
---
## PresentmentMailSyncResponse class

Classe di risposta di sincronizzazione della posta di presentazione fattura.

```csharp
public class PresentmentMailSyncResponse : AbstractSyncResponse
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [PresentmentMailSyncResponse](presentmentmailsyncresponse)() | Inizializza una nuova istanza della classe [`PresentmentMailSyncResponse`](../presentmentmailsyncresponse). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Sì se il token nella richiesta di sincronizzazione è più vecchio della prima voce nella tabella della cronologia del server. In questo caso, alcune risposte sono state perse. No se il token nella richiesta di sincronizzazione è più recente o corrisponde a un token nella tabella della cronologia del server. |
| [OfxExtension](../../aspose.finance.ofx.billerdelivery/presentmentmailsyncresponse/ofxextension) { get; set; } | Ottiene o imposta il [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [PresentmentAccountFrom](../../aspose.finance.ofx.billerdelivery/presentmentmailsyncresponse/presentmentaccountfrom) { get; set; } | Ottiene o imposta l'origine di [`PresentmentAccount`](../../aspose.finance.ofx/presentmentaccount). |
| [PresentmentMailTransactionResponses](../../aspose.finance.ofx.billerdelivery/presentmentmailsyncresponse/presentmentmailtransactionresponses) { get; set; } | Ottiene o imposta la raccolta di [`PresentmentMailTransactionResponse`](../presentmentmailtransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Ottiene o imposta il nuovo token di sincronizzazione. |

### Vedi anche

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
