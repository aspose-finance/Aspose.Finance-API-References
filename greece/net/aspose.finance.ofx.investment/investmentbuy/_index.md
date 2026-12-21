---
title: "InvestmentBuy"
second_title: "Aspose.Finance για .NET API Αναφορά"
description: "Investment buy transaction κλάση."
type: docs
weight: 2950
url: /el/net/aspose.finance.ofx.investment/investmentbuy/
---
## InvestmentBuy class

Investment buy transaction κλάση.

```csharp
public class InvestmentBuy : AbstractInvestmentTransaction
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [InvestmentBuy](investmentbuy)() | Αρχικοποιεί ένα νέο αντικείμενο της κλάσης [`InvestmentBuy`](../investmentbuy). |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Commission](../../aspose.finance.ofx.investment/investmentbuy/commission) { get; set; } | Λαμβάνει ή ορίζει την προμήθεια της συναλλαγής. |
| [Currency](../../aspose.finance.ofx.investment/investmentbuy/currency) { get; set; } | Λαμβάνει ή ορίζει το [`Currency`](./currency). |
| [Fees](../../aspose.finance.ofx.investment/investmentbuy/fees) { get; set; } | Λαμβάνει ή ορίζει τα τέλη που εφαρμόζονται στην εμπορία. |
| [Investment401kSource](../../aspose.finance.ofx.investment/investmentbuy/investment401ksource) { get; set; } | Λαμβάνει ή ορίζει την πηγή χρημάτων για αυτή τη συναλλαγή. |
| [InvestmentTransaction](../../aspose.finance.ofx.investment/abstractinvestmenttransaction/investmenttransaction) { get; set; } | Λαμβάνει ή ορίζει το [`InvestmentTransaction`](../abstractinvestmenttransaction/investmenttransaction). |
| [Load](../../aspose.finance.ofx.investment/investmentbuy/load) { get; set; } | Λαμβάνει ή ορίζει το φορτίο στη συναλλαγή. |
| [LoanId](../../aspose.finance.ofx.investment/investmentbuy/loanid) { get; set; } | Λαμβάνει ή ορίζει αν η συναλλαγή οφείλεται σε δάνειο ή αποπληρωμή δανείου, και ποιο δάνειο ήταν. Μόνο για λογαριασμούς 401(k). |
| [LoanInterest](../../aspose.finance.ofx.investment/investmentbuy/loaninterest) { get; set; } | Λαμβάνει ή ορίζει το ποσό του τόκου στην αποπληρωμή δανείου. Μόνο για λογαριασμούς 401(k). |
| [LoanPrincipal](../../aspose.finance.ofx.investment/investmentbuy/loanprincipal) { get; set; } | Λαμβάνει ή ορίζει το ποσό του κεφαλαίου στην αποπληρωμή δανείου. Μόνο για λογαριασμούς 401(k). |
| [Markup](../../aspose.finance.ofx.investment/investmentbuy/markup) { get; set; } | Λαμβάνει ή ορίζει το τμήμα της τιμής μονάδας που αποδίδεται στο περιθώριο του διανομέα. |
| [OriginCurrency](../../aspose.finance.ofx.investment/investmentbuy/origincurrency) { get; set; } | Λαμβάνει ή ορίζει την προέλευση του [`Currency`](./currency). |
| [PayrollDate](../../aspose.finance.ofx.investment/investmentbuy/payrolldate) { get; set; } | Λαμβάνει ή ορίζει την ημερομηνία που τα κεφάλαια για αυτή τη συναλλαγή ελήφθησαν μέσω αφαίρεσης από μισθό για λογαριασμούς 401(k). |
| [PriorYearContribution](../../aspose.finance.ofx.investment/investmentbuy/prioryearcontribution) { get; set; } | Λαμβάνει ή ορίζει εάν αυτή η αγορά πραγματοποιήθηκε με συνεισφορά του προηγούμενου έτους για λογαριασμούς 401(k). |
| [SecurityId](../../aspose.finance.ofx.investment/investmentbuy/securityid) { get; set; } | Λαμβάνει ή ορίζει το [`SecurityId`](./securityid). |
| [SubAccountFund](../../aspose.finance.ofx.investment/investmentbuy/subaccountfund) { get; set; } | Λαμβάνει ή ορίζει από πού προήλθε ή πού πήγε το χρήμα για τη συναλλαγή. |
| [SubAccountSecurity](../../aspose.finance.ofx.investment/investmentbuy/subaccountsecurity) { get; set; } | Λαμβάνει ή ορίζει τον τύπο υπολογαριασμού για το χρηματοοικονομικό μέσο |
| [Taxes](../../aspose.finance.ofx.investment/investmentbuy/taxes) { get; set; } | Λαμβάνει ή ορίζει τους φόρους στην εμπορία. |
| [Total](../../aspose.finance.ofx.investment/investmentbuy/total) { get; set; } | Λαμβάνει ή ορίζει το σύνολο της συναλλαγής. |
| [UnitPrice](../../aspose.finance.ofx.investment/investmentbuy/unitprice) { get; set; } | Λαμβάνει ή ορίζει την τιμή ανά κοινά αναφερόμενη μονάδα. Δεν περιλαμβάνει περιθώριο κέρδους/ζημίας. Τιμή μετοχής για μετοχές, αμοιβαία κεφάλαια και άλλα. Ποσοστό ονομαστικής αξίας για ομόλογα. Ανά μετοχή (όχι σύμβαση) για επιλογές. |
| [Units](../../aspose.finance.ofx.investment/investmentbuy/units) { get; set; } | Λαμβάνει ή ορίζει τις μονάδες. Για ενέργειες βάσει security εκτός από διαίρεση μετοχών. Μετοχές για μετοχές, αμοιβαία κεφάλαια και άλλα. Ονομαστική αξία για ομόλογα. Συμβάσεις για επιλογές. |

### Δείτε επίσης

* class [AbstractInvestmentTransaction](../abstractinvestmenttransaction)
* namespace [Aspose.Finance.Ofx.Investment](../../aspose.finance.ofx.investment)
* assembly [Aspose.Finance](../../)

<!-- ΜΗΝ ΕΠΕΞΕΡΓΑΣΕΤΕ: δημιουργήθηκε από το xmldocmd για το Aspose.Finance.dll -->
