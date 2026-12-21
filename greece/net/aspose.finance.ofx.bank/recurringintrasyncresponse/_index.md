---
title: "RecurringIntraSyncResponse"
second_title: "Aspose.Finance για .NET API Αναφορά"
description: "Κλάση απάντησης συγχρονισμού επαναλαμβανόμενης ενδοτραπεζικής συναλλαγής."
type: docs
weight: 600
url: /el/net/aspose.finance.ofx.bank/recurringintrasyncresponse/
---
## RecurringIntraSyncResponse class

Κλάση απάντησης συγχρονισμού επαναλαμβανόμενης ενδοτραπεζικής συναλλαγής.

```csharp
public class RecurringIntraSyncResponse : AbstractSyncResponse
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [RecurringIntraSyncResponse](recurringintrasyncresponse)() | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης [`RecurringIntraSyncResponse`](../recurringintrasyncresponse). |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/recurringintrasyncresponse/accountfrom) { get; set; } | Λαμβάνει ή ορίζει το from του [`BankAccount`](../../aspose.finance.ofx/bankaccount) ή του [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) ή του [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ναι εάν το διακριτικό στο αίτημα συγχρονισμού είναι παλαιότερο από την πιο πρώιμη εγγραφή στον πίνακα ιστορικού του διακομιστή. Σε αυτήν την περίπτωση, κάποιες απαντήσεις έχουν χαθεί. Όχι εάν το διακριτικό στο αίτημα συγχρονισμού είναι νεότερο ή ταιριάζει με ένα διακριτικό στον πίνακα ιστορικού του διακομιστή. |
| [OfxExtension](../../aspose.finance.ofx.bank/recurringintrasyncresponse/ofxextension) { get; set; } | Λαμβάνει ή ορίζει το [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [RecurringIntraTransactionResponses](../../aspose.finance.ofx.bank/recurringintrasyncresponse/recurringintratransactionresponses) { get; set; } | Λαμβάνει ή ορίζει τη συλλογή των [`RecurringIntraTransactionResponse`](../recurringintratransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Λαμβάνει ή ορίζει το νέο διακριτικό συγχρονισμού. |

### Δείτε επίσης

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- ΜΗΝ ΕΠΕΞΕΡΓΑΣΕΤΕ: δημιουργήθηκε από το xmldocmd για το Aspose.Finance.dll -->
