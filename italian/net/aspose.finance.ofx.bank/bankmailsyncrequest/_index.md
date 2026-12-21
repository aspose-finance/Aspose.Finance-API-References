---
title: "BankMailSyncRequest"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Classe di richiesta di sincronizzazione della posta bancaria."
type: docs
weight: 330
url: /it/net/aspose.finance.ofx.bank/bankmailsyncrequest/
---
## BankMailSyncRequest class

Classe di richiesta di sincronizzazione della posta bancaria.

```csharp
public class BankMailSyncRequest : AbstractSyncRequest
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [BankMailSyncRequest](bankmailsyncrequest)() | Inizializza una nuova istanza della classe [`BankMailSyncRequest`](../bankmailsyncrequest). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/bankmailsyncrequest/accountfrom) { get; set; } | Ottiene o imposta il from di [`BankAccount`](../../aspose.finance.ofx/bankaccount) o [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount). |
| [BankMailTransactionRequests](../../aspose.finance.ofx.bank/bankmailsyncrequest/bankmailtransactionrequests) { get; set; } | Ottiene o imposta la collezione di [`BankMailTransactionRequest`](../bankmailtransactionrequest). |
| [IncludeImages](../../aspose.finance.ofx.bank/bankmailsyncrequest/includeimages) { get; set; } | True se il client accetta email con immagini nel corpo del messaggio. False se il client non accetta email con immagini nel corpo del messaggio. |
| [OfxExtension](../../aspose.finance.ofx.bank/bankmailsyncrequest/ofxextension) { get; set; } | Ottiene o imposta il [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Refresh](../../aspose.finance.ofx/abstractsyncrequest/refresh) { get; set; } | Ottiene o imposta se richiedere l'aggiornamento dello stato corrente. |
| [RejectIfMisssing](../../aspose.finance.ofx/abstractsyncrequest/rejectifmisssing) { get; set; } | Se sì, non elaborare le richieste se il token client è scaduto. |
| [Token](../../aspose.finance.ofx/abstractsyncrequest/token) { get; set; } | Ottiene o imposta il token. |
| [TokenOnly](../../aspose.finance.ofx/abstractsyncrequest/tokenonly) { get; set; } | Ottiene o imposta se richiedere solo il token corrente senza la cronologia. |
| [UseHtml](../../aspose.finance.ofx.bank/bankmailsyncrequest/usehtml) { get; set; } | True se il client desidera una risposta HTML, False se il client desidera testo semplice. |

### Vedi anche

* class [AbstractSyncRequest](../../aspose.finance.ofx/abstractsyncrequest)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
