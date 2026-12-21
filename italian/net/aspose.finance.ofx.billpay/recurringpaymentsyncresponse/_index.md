---
title: "RecurringPaymentSyncResponse"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Classe di risposta di sincronizzazione del pagamento ricorrente."
type: docs
weight: 1350
url: /it/net/aspose.finance.ofx.billpay/recurringpaymentsyncresponse/
---
## RecurringPaymentSyncResponse class

Classe di risposta di sincronizzazione del pagamento ricorrente.

```csharp
public class RecurringPaymentSyncResponse : AbstractSyncResponse
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [RecurringPaymentSyncResponse](recurringpaymentsyncresponse)() | Inizializza una nuova istanza della classe [`RecurringPaymentSyncResponse`](../recurringpaymentsyncresponse). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [BankAccountFrom](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/bankaccountfrom) { get; set; } | Ottiene o imposta il mittente di [`BankAccount`](../../aspose.finance.ofx/bankaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Sì se il token nella richiesta di sincronizzazione è più vecchio della prima voce nella tabella della cronologia del server. In questo caso, alcune risposte sono state perse. No se il token nella richiesta di sincronizzazione è più recente o corrisponde a un token nella tabella della cronologia del server. |
| [OfxExtension](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/ofxextension) { get; set; } | Ottiene o imposta il [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [RecurringPaymentTransactionResponses](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/recurringpaymenttransactionresponses) { get; set; } | Ottiene o imposta la collezione di [`RecurringPaymentTransactionResponse`](../recurringpaymenttransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Ottiene o imposta il nuovo token di sincronizzazione. |

### Vedi anche

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
