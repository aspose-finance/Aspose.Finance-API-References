---
title: "InterSyncRequest"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Classe di richiesta di sincronizzazione della transazione interbancaria."
type: docs
weight: 2460
url: /it/net/aspose.finance.ofx.intertransfer/intersyncrequest/
---
## InterSyncRequest class

Classe di richiesta di sincronizzazione della transazione interbancaria.

```csharp
public class InterSyncRequest : AbstractSyncRequest
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [InterSyncRequest](intersyncrequest)() | Inizializza una nuova istanza della classe [`InterSyncRequest`](../intersyncrequest). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.intertransfer/intersyncrequest/accountfrom) { get; set; } | Ottiene o imposta il mittente di [`BankAccount`](../../aspose.finance.ofx/bankaccount) o di [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) o di [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [InterTransactionRequests](../../aspose.finance.ofx.intertransfer/intersyncrequest/intertransactionrequests) { get; set; } | Ottiene o imposta la collezione di [`InterTransactionRequest`](../intertransactionrequest). |
| [OfxExtension](../../aspose.finance.ofx.intertransfer/intersyncrequest/ofxextension) { get; set; } | Ottiene o imposta il [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Refresh](../../aspose.finance.ofx/abstractsyncrequest/refresh) { get; set; } | Ottiene o imposta se richiedere l'aggiornamento dello stato corrente. |
| [RejectIfMisssing](../../aspose.finance.ofx/abstractsyncrequest/rejectifmisssing) { get; set; } | Se sì, non elaborare le richieste se il token client è scaduto. |
| [Token](../../aspose.finance.ofx/abstractsyncrequest/token) { get; set; } | Ottiene o imposta il token. |
| [TokenOnly](../../aspose.finance.ofx/abstractsyncrequest/tokenonly) { get; set; } | Ottiene o imposta se richiedere solo il token corrente senza la cronologia. |

### Vedi anche

* class [AbstractSyncRequest](../../aspose.finance.ofx/abstractsyncrequest)
* namespace [Aspose.Finance.Ofx.InterTransfer](../../aspose.finance.ofx.intertransfer)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
