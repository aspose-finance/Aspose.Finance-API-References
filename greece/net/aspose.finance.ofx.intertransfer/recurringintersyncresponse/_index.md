---
title: "RecurringInterSyncResponse"
second_title: "Aspose.Finance για .NET API Αναφορά"
description: "Κλάση απόκρισης συγχρονισμού επαναλαμβανόμενης διατραπεζικής συναλλαγής."
type: docs
weight: 2570
url: /el/net/aspose.finance.ofx.intertransfer/recurringintersyncresponse/
---
## RecurringInterSyncResponse class

Κλάση απόκρισης συγχρονισμού επαναλαμβανόμενης διατραπεζικής συναλλαγής.

```csharp
public class RecurringInterSyncResponse : AbstractSyncResponse
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [RecurringInterSyncResponse](recurringintersyncresponse)() | Αρχικοποιεί μια νέα παρουσία της κλάσης [`RecurringInterSyncResponse`](../recurringintersyncresponse). |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.intertransfer/recurringintersyncresponse/accountfrom) { get; set; } | Λαμβάνει ή ορίζει το from του [`BankAccount`](../../aspose.finance.ofx/bankaccount) ή του [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) ή του [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ναι εάν το διακριτικό στο αίτημα συγχρονισμού είναι παλαιότερο από την πιο πρώιμη εγγραφή στον πίνακα ιστορικού του διακομιστή. Σε αυτήν την περίπτωση, κάποιες απαντήσεις έχουν χαθεί. Όχι εάν το διακριτικό στο αίτημα συγχρονισμού είναι νεότερο ή ταιριάζει με ένα διακριτικό στον πίνακα ιστορικού του διακομιστή. |
| [OfxExtension](../../aspose.finance.ofx.intertransfer/recurringintersyncresponse/ofxextension) { get; set; } | Λαμβάνει ή ορίζει το [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [RecurringInterTransactionResponses](../../aspose.finance.ofx.intertransfer/recurringintersyncresponse/recurringintertransactionresponses) { get; set; } | Λαμβάνει ή ορίζει τη συλλογή των [`RecurringInterTransactionResponse`](../recurringintertransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Λαμβάνει ή ορίζει το νέο διακριτικό συγχρονισμού. |

### Δείτε επίσης

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.InterTransfer](../../aspose.finance.ofx.intertransfer)
* assembly [Aspose.Finance](../../)

<!-- ΜΗΝ ΕΠΕΞΕΡΓΑΣΕΤΕ: δημιουργήθηκε από το xmldocmd για το Aspose.Finance.dll -->
