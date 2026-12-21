---
title: "BillPayMessageSetV1"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Versione 1 del set di messaggi per il pagamento delle bollette."
type: docs
weight: 4420
url: /it/net/aspose.finance.ofx.profile/billpaymessagesetv1/
---
## BillPayMessageSetV1 class

Versione 1 del set di messaggi per il pagamento delle bollette.

```csharp
public class BillPayMessageSetV1 : AbstractMessageSetVersion
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [BillPayMessageSetV1](billpaymessagesetv1)() | Inizializza una nuova istanza della classe [`BillPayMessageSetV1`](../billpaymessagesetv1). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [BillPresentmentContext](../../aspose.finance.ofx.profile/billpaymessagesetv1/billpresentmentcontext) { get; set; } | Ottiene o imposta se il provider di pagamento supporta le informazioni di contesto di presentazione della fattura nelle operazioni di pagamento. |
| [CanAddPayee](../../aspose.finance.ofx.profile/billpaymessagesetv1/canaddpayee) { get; set; } | Ottiene o imposta se l'utente può aggiungere beneficiari. Se falso, l'utente è limitato ai beneficiari aggiunti all'elenco dei beneficiari dell'utente dal sistema di pagamento. |
| [CanModificationModels](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationmodels) { get; set; } | Ottiene o imposta se sono consentite modifiche ai modelli. |
| [CanModificationPayments](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationpayments) { get; set; } | Ottiene o imposta se sono consentite modifiche ai pagamenti. |
| [DaysWithdrawal](../../aspose.finance.ofx.profile/billpaymessagesetv1/dayswithdrawal) { get; set; } | Ottiene o imposta lo scostamento alla data di prelievo. |
| [DefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/defaultdaystopay) { get; set; } | Ottiene o imposta il numero predefinito di giorni per pagare con assegno (escluso il trasferimento). |
| [DifferentFirstPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentfirstpayment) { get; set; } | Ottiene o imposta se è supportata la specifica di un importo diverso per il primo pagamento generato da un modello |
| [DifferentLastPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentlastpayment) { get; set; } | Ottiene o imposta se è supportata la specifica di un importo diverso per l'ultimo pagamento generato da un modello |
| [HasExtendedPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/hasextendedpayment) { get; set; } | Ottiene o imposta se supporta il pagamento aziendale !:ExtendedPayment. |
| [MessageSetCore](../../aspose.finance.ofx.profile/abstractmessagesetversion/messagesetcore) { get; set; } | Ottiene o imposta il [`MessageSetCore`](../abstractmessagesetversion/messagesetcore). |
| [ModelWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/modelwindow) { get; set; } | Ottiene o imposta la finestra del modello; il numero di giorni prima che una transazione ricorrente sia programmata per l'elaborazione e venga istanziata nel sistema. |
| [PaymentByAddress](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbyaddress) { get; set; } | Ottiene o imposta se supporta i pagamenti ai beneficiari identificati dall'indirizzo di fatturazione, cioè il [`Payee`](../../aspose.finance.ofx/payee). |
| [PaymentByPayeeId](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbypayeeid) { get; set; } | Ottiene o imposta se supporta i pagamenti ai beneficiari identificati da un ID beneficiario fornito dal server. |
| [PaymentByTransfer](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbytransfer) { get; set; } | Ottiene o imposta se i pagamenti ai beneficiari sono identificati dal conto di destinazione |
| [PostProcessWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/postprocesswindow) { get; set; } | Ottiene o imposta il numero di giorni dopo l'elaborazione di una transazione in cui è accessibile per richieste di stato. |
| [ProcessingDaysOffs](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingdaysoffs) { get; set; } | Ottiene o imposta i giorni della settimana in cui non avviene alcuna elaborazione. |
| [ProcessingEndTime](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingendtime) { get; set; } | Ottiene o imposta l'ora del giorno in cui termina l'elaborazione della giornata. |
| [StatusViaMods](../../aspose.finance.ofx.profile/billpaymessagesetv1/statusviamods) { get; set; } | Se vero, il server supporta la comunicazione delle modifiche di stato dei pagamenti avviate dal server mediante il messaggio !:PaymentModResponse. |
| [TransferDaysWithdraw](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdayswithdraw) { get; set; } | Ottiene o imposta il numero di giorni prima della data di elaborazione in cui i fondi vengono prelevati per il pagamento tramite trasferimento. |
| [TransferDefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdefaultdaystopay) { get; set; } | Ottiene o imposta il numero predefinito di giorni per pagare tramite trasferimento. |

### Vedi anche

* class [AbstractMessageSetVersion](../abstractmessagesetversion)
* namespace [Aspose.Finance.Ofx.Profile](../../aspose.finance.ofx.profile)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
