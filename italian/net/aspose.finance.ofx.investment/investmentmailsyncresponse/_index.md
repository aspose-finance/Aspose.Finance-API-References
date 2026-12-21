---
title: "InvestmentMailSyncResponse"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Classe della risposta di sincronizzazione email di investimento."
type: docs
weight: 3010
url: /it/net/aspose.finance.ofx.investment/investmentmailsyncresponse/
---
## InvestmentMailSyncResponse class

Classe della risposta di sincronizzazione email di investimento.

```csharp
public class InvestmentMailSyncResponse : AbstractSyncResponse
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [InvestmentMailSyncResponse](investmentmailsyncresponse)() | Inizializza una nuova istanza della classe [`InvestmentMailSyncResponse`](../investmentmailsyncresponse). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [InvestmentAccountFrom](../../aspose.finance.ofx.investment/investmentmailsyncresponse/investmentaccountfrom) { get; set; } | Ottiene o imposta il valore 'from' di [`InvestmentAccount`](../../aspose.finance.ofx/investmentaccount). |
| [InvestmentMailTransactionResponses](../../aspose.finance.ofx.investment/investmentmailsyncresponse/investmentmailtransactionresponses) { get; set; } | Ottiene o imposta la collezione di [`InvestmentMailTransactionResponse`](../investmentmailtransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Sì se il token nella richiesta di sincronizzazione è più vecchio della prima voce nella tabella della cronologia del server. In questo caso, alcune risposte sono state perse. No se il token nella richiesta di sincronizzazione è più recente o corrisponde a un token nella tabella della cronologia del server. |
| [OfxExtension](../../aspose.finance.ofx.investment/investmentmailsyncresponse/ofxextension) { get; set; } | Ottiene o imposta il [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Ottiene o imposta il nuovo token di sincronizzazione. |

### Vedi anche

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Investment](../../aspose.finance.ofx.investment)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
