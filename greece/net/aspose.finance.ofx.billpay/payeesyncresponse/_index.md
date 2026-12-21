---
title: "PayeeSyncResponse"
second_title: "Aspose.Finance για .NET API Αναφορά"
description: "Κλάση απάντησης συγχρονισμού λίστας δικαιούχων."
type: docs
weight: 1020
url: /el/net/aspose.finance.ofx.billpay/payeesyncresponse/
---
## PayeeSyncResponse class

Κλάση απάντησης συγχρονισμού λίστας δικαιούχων.

```csharp
public class PayeeSyncResponse : AbstractSyncResponse
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [PayeeSyncResponse](payeesyncresponse)() | Αρχικοποιεί μια νέα παρουσία της κλάσης [`PayeeSyncResponse`](../payeesyncresponse). |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ναι εάν το διακριτικό στο αίτημα συγχρονισμού είναι παλαιότερο από την πιο πρώιμη εγγραφή στον πίνακα ιστορικού του διακομιστή. Σε αυτήν την περίπτωση, κάποιες απαντήσεις έχουν χαθεί. Όχι εάν το διακριτικό στο αίτημα συγχρονισμού είναι νεότερο ή ταιριάζει με ένα διακριτικό στον πίνακα ιστορικού του διακομιστή. |
| [OfxExtension](../../aspose.finance.ofx.billpay/payeesyncresponse/ofxextension) { get; set; } | Λαμβάνει ή ορίζει το [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [PayeeTransactionResponses](../../aspose.finance.ofx.billpay/payeesyncresponse/payeetransactionresponses) { get; set; } | Λαμβάνει ή ορίζει τη συλλογή των [`PayeeTransactionResponse`](../payeetransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Λαμβάνει ή ορίζει το νέο διακριτικό συγχρονισμού. |

### Δείτε επίσης

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- ΜΗΝ ΕΠΕΞΕΡΓΑΣΕΤΕ: δημιουργήθηκε από το xmldocmd για το Aspose.Finance.dll -->
