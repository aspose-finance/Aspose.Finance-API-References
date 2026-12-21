---
title: "BillPayMessageSetV1"
second_title: "Aspose.Finance για .NET API Αναφορά"
description: "Έκδοση 1 του συνόλου μηνυμάτων πληρωμής λογαριασμών."
type: docs
weight: 4420
url: /el/net/aspose.finance.ofx.profile/billpaymessagesetv1/
---
## BillPayMessageSetV1 class

Έκδοση 1 του συνόλου μηνυμάτων πληρωμής λογαριασμών.

```csharp
public class BillPayMessageSetV1 : AbstractMessageSetVersion
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [BillPayMessageSetV1](billpaymessagesetv1)() | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης [`BillPayMessageSetV1`](../billpaymessagesetv1). |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [BillPresentmentContext](../../aspose.finance.ofx.profile/billpaymessagesetv1/billpresentmentcontext) { get; set; } | Λαμβάνει ή ορίζει αν ο πάροχος πληρωμών υποστηρίζει πληροφορίες περιβάλλοντος παρουσίασης λογαριασμού στις λειτουργίες πληρωμής. |
| [CanAddPayee](../../aspose.finance.ofx.profile/billpaymessagesetv1/canaddpayee) { get; set; } | Λαμβάνει ή ορίζει αν ο χρήστης μπορεί να προσθέσει δικαιούχους. Εάν είναι ψευδές, ο χρήστης περιορίζεται στους δικαιούχους που έχουν προστεθεί στη λίστα δικαιούχων του χρήστη από το σύστημα πληρωμών. |
| [CanModificationModels](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationmodels) { get; set; } | Λαμβάνει ή ορίζει αν επιτρέπονται τροποποιήσεις στα μοντέλα. |
| [CanModificationPayments](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationpayments) { get; set; } | Λαμβάνει ή ορίζει αν επιτρέπονται τροποποιήσεις στις πληρωμές. |
| [DaysWithdrawal](../../aspose.finance.ofx.profile/billpaymessagesetv1/dayswithdrawal) { get; set; } | Λαμβάνει ή ορίζει τη μετατόπιση στην ημερομηνία ανάληψης. |
| [DefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/defaultdaystopay) { get; set; } | Λαμβάνει ή ορίζει τον προεπιλεγμένο αριθμό ημερών για πληρωμή με επιταγή (εκτός μεταφοράς). |
| [DifferentFirstPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentfirstpayment) { get; set; } | Λαμβάνει ή ορίζει εάν υποστηρίζεται ο καθορισμός διαφορετικού ποσού για την πρώτη πληρωμή που δημιουργείται από ένα μοντέλο |
| [DifferentLastPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentlastpayment) { get; set; } | Λαμβάνει ή ορίζει εάν υποστηρίζεται ο καθορισμός διαφορετικού ποσού για την τελευταία πληρωμή που δημιουργείται από ένα μοντέλο |
| [HasExtendedPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/hasextendedpayment) { get; set; } | Λαμβάνει ή ορίζει εάν υποστηρίζεται η επιχειρηματική πληρωμή !:ExtendedPayment. |
| [MessageSetCore](../../aspose.finance.ofx.profile/abstractmessagesetversion/messagesetcore) { get; set; } | Λαμβάνει ή ορίζει το [`MessageSetCore`](../abstractmessagesetversion/messagesetcore). |
| [ModelWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/modelwindow) { get; set; } | Λαμβάνει ή ορίζει το παράθυρο μοντέλου· τον αριθμό ημερών πριν από την προγραμματισμένη επεξεργασία μιας επαναλαμβανόμενης συναλλαγής, όταν αυτή δημιουργείται στο σύστημα. |
| [PaymentByAddress](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbyaddress) { get; set; } | Λαμβάνει ή ορίζει εάν υποστηρίζονται πληρωμές σε δικαιούχους που προσδιορίζονται με τη διεύθυνση χρέωσης, δηλαδή το [`Payee`](../../aspose.finance.ofx/payee). |
| [PaymentByPayeeId](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbypayeeid) { get; set; } | Λαμβάνει ή ορίζει εάν υποστηρίζονται πληρωμές σε δικαιούχους που προσδιορίζονται με αναγνωριστικό δικαιούχου που παρέχεται από τον διακομιστή. |
| [PaymentByTransfer](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbytransfer) { get; set; } | Λαμβάνει ή ορίζει εάν οι πληρωμές σε δικαιούχους που προσδιορίζονται με λογαριασμό προορισμού |
| [PostProcessWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/postprocesswindow) { get; set; } | Λαμβάνει ή ορίζει τον αριθμό ημερών μετά την επεξεργασία μιας συναλλαγής, κατά τις οποίες είναι προσβάσιμη για ερωτήματα κατάστασης. |
| [ProcessingDaysOffs](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingdaysoffs) { get; set; } | Λαμβάνει ή ορίζει τις ημέρες της εβδομάδας που δεν πραγματοποιείται επεξεργασία. |
| [ProcessingEndTime](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingendtime) { get; set; } | Λαμβάνει ή ορίζει την ώρα της ημέρας που λήγει η επεξεργασία της ημέρας. |
| [StatusViaMods](../../aspose.finance.ofx.profile/billpaymessagesetv1/statusviamods) { get; set; } | Εάν είναι true, ο διακομιστής υποστηρίζει την επικοινωνία αλλαγών κατάστασης πληρωμής που ξεκινούν από τον διακομιστή μέσω του μηνύματος !:PaymentModResponse. |
| [TransferDaysWithdraw](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdayswithdraw) { get; set; } | Λαμβάνει ή ορίζει τον αριθμό ημερών πριν από την ημερομηνία επεξεργασίας που τα κεφάλαια αφαιρούνται για πληρωμή μέσω μεταφοράς. |
| [TransferDefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdefaultdaystopay) { get; set; } | Λαμβάνει ή ορίζει τον προεπιλεγμένο αριθμό ημερών για πληρωμή μέσω μεταφοράς. |

### Δείτε επίσης

* class [AbstractMessageSetVersion](../abstractmessagesetversion)
* namespace [Aspose.Finance.Ofx.Profile](../../aspose.finance.ofx.profile)
* assembly [Aspose.Finance](../../)

<!-- ΜΗΝ ΕΠΕΞΕΡΓΑΣΕΤΕ: δημιουργήθηκε από το xmldocmd για το Aspose.Finance.dll -->
