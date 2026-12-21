---
title: "StatementTransaction"
second_title: "Aspose.Finance για .NET API Αναφορά"
description: "Αυτή η κλάση περιγράφει μια μοναδική συναλλαγή. Αναγνωρίζει τον τύπο της συναλλαγής και την ημερομηνία καταχώρησής της. Η κλάση μπορεί επίσης να παρέχει πρόσθετες πληροφορίες για να βοηθήσει τον πελάτη να αναγνωρίσει τη συναλλαγή, όπως αριθμό επιταγής, όνομα δικαιούχου και σημείωση. Η συναλλαγή μπορεί να έχει έναν Standard Industrial Code που μπορεί να χρησιμοποιήσει ο πελάτης για την κατηγοριοποίηση της συναλλαγής."
type: docs
weight: 5730
url: /el/net/aspose.finance.ofx/statementtransaction/
---
## StatementTransaction class

Αυτή η κλάση περιγράφει μια ενιαία συναλλαγή. Αναγνωρίζει τον τύπο της συναλλαγής και την ημερομηνία καταχώρησής της. Η κλάση μπορεί επίσης να παρέχει πρόσθετες πληροφορίες για να βοηθήσει τον πελάτη να αναγνωρίσει τη συναλλαγή: αριθμός επιταγής, όνομα δικαιούχου και σημείωση. Η συναλλαγή μπορεί να έχει έναν Standard Industrial Code που μπορεί να χρησιμοποιήσει ο πελάτης για την κατηγοριοποίηση της συναλλαγής.

```csharp
public class StatementTransaction
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [StatementTransaction](statementtransaction)() | Αρχικοποιεί μια νέα παρουσία της κλάσης [`StatementTransaction`](../statementtransaction). |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [AccountTo](../../aspose.finance.ofx/statementtransaction/accountto) { get; set; } | Αποκτά ή ορίζει τον λογαριασμό προορισμού, [`BankAccount`](../bankaccount) ή [`CreditCardAccount`](../creditcardaccount). |
| [AvailableDate](../../aspose.finance.ofx/statementtransaction/availabledate) { get; set; } | Αποκτά ή ορίζει την ημερομηνία διαθεσιμότητας των κεφαλαίων (ημερομηνία αξίας). |
| [CheckNumber](../../aspose.finance.ofx/statementtransaction/checknumber) { get; set; } | Λαμβάνει ή ορίζει τον αριθμό επιταγής. |
| [CorrectFinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/correctfinancialinstitutiontransactionid) { get; set; } | Αποκτά ή ορίζει το διορθωμένο αναγνωριστικό συναλλαγής. Εάν υπάρχει, το FinancialInstitutionTransactionId μιας προηγούμενης αποσταλμένης συναλλαγής που διορθώνεται από αυτήν την εγγραφή. |
| [CorrectiveAction](../../aspose.finance.ofx/statementtransaction/correctiveaction) { get; set; } | Λαμβάνει ή ορίζει τη διορθωτική ενέργεια. |
| [Currency](../../aspose.finance.ofx/statementtransaction/currency) { get; set; } | Λαμβάνει ή ορίζει το [`Currency`](./currency). |
| [ExtendedName](../../aspose.finance.ofx/statementtransaction/extendedname) { get; set; } | Λαμβάνει ή ορίζει το εκτεταμένο όνομα του δικαιούχου ή την περιγραφή της συναλλαγής. |
| [FinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/financialinstitutiontransactionid) { get; set; } | Λαμβάνει ή ορίζει το ID συναλλαγής που εκδίδεται από το χρηματοπιστωτικό ίδρυμα. |
| [ImageDatas](../../aspose.finance.ofx/statementtransaction/imagedatas) { get; set; } | Αποκτά ή ορίζει τη συλλογή των [`ImageData`](../imagedata). |
| [Investment401kSource](../../aspose.finance.ofx/statementtransaction/investment401ksource) { get; set; } | Αποκτά ή ορίζει την πηγή χρημάτων για αυτή τη συναλλαγή. |
| [Memo](../../aspose.finance.ofx/statementtransaction/memo) { get; set; } | Λαμβάνει ή ορίζει τις επιπλέον πληροφορίες. |
| [Name](../../aspose.finance.ofx/statementtransaction/name) { get; set; } | Λαμβάνει ή ορίζει το όνομα του δικαιούχου ή την περιγραφή της συναλλαγής. |
| [OriginCurrency](../../aspose.finance.ofx/statementtransaction/origincurrency) { get; set; } | Λαμβάνει ή ορίζει την προέλευση [`Currency`](./currency). |
| [Payee](../../aspose.finance.ofx/statementtransaction/payee) { get; set; } | Αποκτά ή ορίζει το [`Payee`](./payee). |
| [PayeeId](../../aspose.finance.ofx/statementtransaction/payeeid) { get; set; } | Αποκτά ή ορίζει το αναγνωριστικό του δικαιούχου εάν είναι διαθέσιμο. |
| [PostedDate](../../aspose.finance.ofx/statementtransaction/posteddate) { get; set; } | Λαμβάνει ή ορίζει την ημερομηνία που η συναλλαγή καταχωρήθηκε στον λογαριασμό. |
| [ReferenceNumber](../../aspose.finance.ofx/statementtransaction/referencenumber) { get; set; } | Λαμβάνει ή ορίζει τον αριθμό αναφοράς που αναγνωρίζει μοναδικά τη συναλλαγή. |
| [ServerTransactionId](../../aspose.finance.ofx/statementtransaction/servertransactionid) { get; set; } | Λαμβάνει ή ορίζει το αναγνωριστικό συναλλαγής που εκχωρείται από τον διακομιστή. |
| [StandardIndustrialCode](../../aspose.finance.ofx/statementtransaction/standardindustrialcode) { get; set; } | Αποκτά ή ορίζει τον Standard Industrial Code. |
| [TransactionAmount](../../aspose.finance.ofx/statementtransaction/transactionamount) { get; set; } | Λαμβάνει ή ορίζει το ποσό της συναλλαγής. |
| [TransactionType](../../aspose.finance.ofx/statementtransaction/transactiontype) { get; set; } | Αποκτά ή ορίζει τον τύπο της συναλλαγής. |
| [UserDate](../../aspose.finance.ofx/statementtransaction/userdate) { get; set; } | Λαμβάνει ή ορίζει την ημερομηνία που ο χρήστης ξεκίνησε τη συναλλαγή, εάν είναι γνωστή. |

### Δείτε επίσης

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- ΜΗΝ ΕΠΕΞΕΡΓΑΣΕΤΕ: δημιουργήθηκε από το xmldocmd για το Aspose.Finance.dll -->
