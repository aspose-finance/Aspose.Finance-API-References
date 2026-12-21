---
title: "IntraSyncRequest"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Classe di richiesta di sincronizzazione della transazione intrabancaria."
type: docs
weight: 490
url: /it/net/aspose.finance.ofx.bank/intrasyncrequest/
---
## IntraSyncRequest class

Classe di richiesta di sincronizzazione della transazione intrabancaria.

```csharp
public class IntraSyncRequest : AbstractSyncRequest
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [IntraSyncRequest](intrasyncrequest)() | Inizializza una nuova istanza della classe [`IntraSyncRequest`](../intrasyncrequest). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/intrasyncrequest/accountfrom) { get; set; } | Ottiene o imposta il mittente di [`BankAccount`](../../aspose.finance.ofx/bankaccount) o di [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) o di [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [IntraTransactionRequests](../../aspose.finance.ofx.bank/intrasyncrequest/intratransactionrequests) { get; set; } | Ottiene o imposta la collezione di [`IntraTransactionRequest`](../intratransactionrequest). |
| [OfxExtension](../../aspose.finance.ofx.bank/intrasyncrequest/ofxextension) { get; set; } | Ottiene o imposta il [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Refresh](../../aspose.finance.ofx/abstractsyncrequest/refresh) { get; set; } | Ottiene o imposta se richiedere l'aggiornamento dello stato corrente. |
| [RejectIfMisssing](../../aspose.finance.ofx/abstractsyncrequest/rejectifmisssing) { get; set; } | Se sì, non elaborare le richieste se il token client è scaduto. |
| [Token](../../aspose.finance.ofx/abstractsyncrequest/token) { get; set; } | Ottiene o imposta il token. |
| [TokenOnly](../../aspose.finance.ofx/abstractsyncrequest/tokenonly) { get; set; } | Ottiene o imposta se richiedere solo il token corrente senza la cronologia. |

### Vedi anche

* class [AbstractSyncRequest](../../aspose.finance.ofx/abstractsyncrequest)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
