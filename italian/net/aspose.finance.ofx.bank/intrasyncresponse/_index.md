---
title: "IntraSyncResponse"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Classe di risposta di sincronizzazione della transazione intrabancaria."
type: docs
weight: 500
url: /it/net/aspose.finance.ofx.bank/intrasyncresponse/
---
## IntraSyncResponse class

Classe di risposta di sincronizzazione della transazione intrabancaria.

```csharp
public class IntraSyncResponse : AbstractSyncResponse
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [IntraSyncResponse](intrasyncresponse)() | Inizializza una nuova istanza della classe [`IntraSyncResponse`](../intrasyncresponse). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/intrasyncresponse/accountfrom) { get; set; } | Ottiene o imposta il mittente di [`BankAccount`](../../aspose.finance.ofx/bankaccount) o di [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) o di [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [IntraTransactionResponses](../../aspose.finance.ofx.bank/intrasyncresponse/intratransactionresponses) { get; set; } | Ottiene o imposta la collezione di [`IntraTransactionResponse`](../intratransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Sì se il token nella richiesta di sincronizzazione è più vecchio della prima voce nella tabella della cronologia del server. In questo caso, alcune risposte sono state perse. No se il token nella richiesta di sincronizzazione è più recente o corrisponde a un token nella tabella della cronologia del server. |
| [OfxExtension](../../aspose.finance.ofx.bank/intrasyncresponse/ofxextension) { get; set; } | Ottiene o imposta il [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Ottiene o imposta il nuovo token di sincronizzazione. |

### Vedi anche

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
