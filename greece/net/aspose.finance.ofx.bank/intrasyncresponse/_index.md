---
title: "IntraSyncResponse"
second_title: "Aspose.Finance για .NET API Αναφορά"
description: "Κλάση απόκρισης συγχρονισμού ενδοτραπεζικής συναλλαγής."
type: docs
weight: 500
url: /el/net/aspose.finance.ofx.bank/intrasyncresponse/
---
## IntraSyncResponse class

Κλάση απόκρισης συγχρονισμού ενδοτραπεζικής συναλλαγής.

```csharp
public class IntraSyncResponse : AbstractSyncResponse
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [IntraSyncResponse](intrasyncresponse)() | Αρχικοποιεί μια νέα παρουσία της κλάσης [`IntraSyncResponse`](../intrasyncresponse). |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/intrasyncresponse/accountfrom) { get; set; } | Λαμβάνει ή ορίζει το from του [`BankAccount`](../../aspose.finance.ofx/bankaccount) ή του [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) ή του [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [IntraTransactionResponses](../../aspose.finance.ofx.bank/intrasyncresponse/intratransactionresponses) { get; set; } | Λαμβάνει ή ορίζει τη συλλογή των [`IntraTransactionResponse`](../intratransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ναι εάν το διακριτικό στο αίτημα συγχρονισμού είναι παλαιότερο από την πιο πρώιμη εγγραφή στον πίνακα ιστορικού του διακομιστή. Σε αυτήν την περίπτωση, κάποιες απαντήσεις έχουν χαθεί. Όχι εάν το διακριτικό στο αίτημα συγχρονισμού είναι νεότερο ή ταιριάζει με ένα διακριτικό στον πίνακα ιστορικού του διακομιστή. |
| [OfxExtension](../../aspose.finance.ofx.bank/intrasyncresponse/ofxextension) { get; set; } | Λαμβάνει ή ορίζει το [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Λαμβάνει ή ορίζει το νέο διακριτικό συγχρονισμού. |

### Δείτε επίσης

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- ΜΗΝ ΕΠΕΞΕΡΓΑΣΕΤΕ: δημιουργήθηκε από το xmldocmd για το Aspose.Finance.dll -->
