---
title: "InterSyncResponse"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Classe di risposta di sincronizzazione della transazione interbancaria."
type: docs
weight: 2470
url: /it/net/aspose.finance.ofx.intertransfer/intersyncresponse/
---
## InterSyncResponse class

Classe di risposta di sincronizzazione della transazione interbancaria.

```csharp
public class InterSyncResponse : AbstractSyncResponse
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [InterSyncResponse](intersyncresponse)() | Inizializza una nuova istanza della classe [`InterSyncResponse`](../intersyncresponse). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.intertransfer/intersyncresponse/accountfrom) { get; set; } | Ottiene o imposta il mittente di [`BankAccount`](../../aspose.finance.ofx/bankaccount) o di [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) o di [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [InterTransactionResponses](../../aspose.finance.ofx.intertransfer/intersyncresponse/intertransactionresponses) { get; set; } | Ottiene o imposta la collezione di [`InterTransactionResponse`](../intertransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Sì se il token nella richiesta di sincronizzazione è più vecchio della prima voce nella tabella della cronologia del server. In questo caso, alcune risposte sono state perse. No se il token nella richiesta di sincronizzazione è più recente o corrisponde a un token nella tabella della cronologia del server. |
| [OfxExtension](../../aspose.finance.ofx.intertransfer/intersyncresponse/ofxextension) { get; set; } | Ottiene o imposta il [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Ottiene o imposta il nuovo token di sincronizzazione. |

### Vedi anche

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.InterTransfer](../../aspose.finance.ofx.intertransfer)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
