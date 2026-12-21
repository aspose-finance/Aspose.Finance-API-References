---
title: "RecurringPaymentSyncResponse"
second_title: "Aspose.Finance για .NET API Αναφορά"
description: "Κλάση απάντησης συγχρονισμού επαναλαμβανόμενης πληρωμής."
type: docs
weight: 1350
url: /el/net/aspose.finance.ofx.billpay/recurringpaymentsyncresponse/
---
## RecurringPaymentSyncResponse class

Κλάση απάντησης συγχρονισμού επαναλαμβανόμενης πληρωμής.

```csharp
public class RecurringPaymentSyncResponse : AbstractSyncResponse
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [RecurringPaymentSyncResponse](recurringpaymentsyncresponse)() | Αρχικοποιεί μια νέα παρουσία της κλάσης [`RecurringPaymentSyncResponse`](../recurringpaymentsyncresponse). |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [BankAccountFrom](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/bankaccountfrom) { get; set; } | Λαμβάνει ή ορίζει το from του [`BankAccount`](../../aspose.finance.ofx/bankaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ναι εάν το διακριτικό στο αίτημα συγχρονισμού είναι παλαιότερο από την πιο πρώιμη εγγραφή στον πίνακα ιστορικού του διακομιστή. Σε αυτήν την περίπτωση, κάποιες απαντήσεις έχουν χαθεί. Όχι εάν το διακριτικό στο αίτημα συγχρονισμού είναι νεότερο ή ταιριάζει με ένα διακριτικό στον πίνακα ιστορικού του διακομιστή. |
| [OfxExtension](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/ofxextension) { get; set; } | Λαμβάνει ή ορίζει το [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [RecurringPaymentTransactionResponses](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/recurringpaymenttransactionresponses) { get; set; } | Λαμβάνει ή ορίζει τη συλλογή των [`RecurringPaymentTransactionResponse`](../recurringpaymenttransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Λαμβάνει ή ορίζει το νέο διακριτικό συγχρονισμού. |

### Δείτε επίσης

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- ΜΗΝ ΕΠΕΞΕΡΓΑΣΕΤΕ: δημιουργήθηκε από το xmldocmd για το Aspose.Finance.dll -->
