---
title: "StatementTransaction"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Deze klasse beschrijft een enkele transactie. Hij identificeert het type van de transactie en de datum waarop deze is geboekt. De klasse kan ook aanvullende informatie bieden om de klant te helpen de transactie, het chequenummer, de begunstigde, de naam en de notitie te herkennen. De transactie kan een Standard Industrial Code hebben die een klant kan gebruiken om de transactie te categoriseren."
type: docs
weight: 5730
url: /nl/net/aspose.finance.ofx/statementtransaction/
---
## StatementTransaction class

Deze klasse beschrijft een enkele transactie. Ze identificeert het type van de transactie en de datum waarop deze werd geboekt. De klasse kan ook extra informatie bieden om de klant te helpen de transactie te herkennen: chequenummer, begunstigde naam en memo. De transactie kan een Standaard Industriële Code hebben die een client kan gebruiken om de transactie te categoriseren.

```csharp
public class StatementTransaction
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [StatementTransaction](statementtransaction)() | Initialiseert een nieuw exemplaar van de [`StatementTransaction`](../statementtransaction) klasse. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [AccountTo](../../aspose.finance.ofx/statementtransaction/accountto) { get; set; } | Haalt op of stelt de doelrekening in, [`BankAccount`](../bankaccount) of [`CreditCardAccount`](../creditcardaccount). |
| [AvailableDate](../../aspose.finance.ofx/statementtransaction/availabledate) { get; set; } | Haalt op of stelt de datum in waarop fondsen beschikbaar zijn (waarde datum). |
| [CheckNumber](../../aspose.finance.ofx/statementtransaction/checknumber) { get; set; } | Krijgt of stelt het chequenummer in. |
| [CorrectFinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/correctfinancialinstitutiontransactionid) { get; set; } | Haalt op of stelt de gecorrigeerde transactie-ID in. Indien aanwezig, de FinancialInstitutionTransactionId van een eerder verzonden transactie die door dit record wordt gecorrigeerd. |
| [CorrectiveAction](../../aspose.finance.ofx/statementtransaction/correctiveaction) { get; set; } | Krijgt of stelt de corrigerende actie in. |
| [Currency](../../aspose.finance.ofx/statementtransaction/currency) { get; set; } | Haalt op of stelt de [`Currency`](./currency) in. |
| [ExtendedName](../../aspose.finance.ofx/statementtransaction/extendedname) { get; set; } | Krijgt of stelt de uitgebreide naam van de begunstigde of de beschrijving van de transactie in. |
| [FinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/financialinstitutiontransactionid) { get; set; } | Krijgt of stelt de transactie‑ID in die door de financiële instelling is uitgegeven. |
| [ImageDatas](../../aspose.finance.ofx/statementtransaction/imagedatas) { get; set; } | Haalt op of stelt de collectie van [`ImageData`](../imagedata) in. |
| [Investment401kSource](../../aspose.finance.ofx/statementtransaction/investment401ksource) { get; set; } | Haalt op of stelt de bron van contant geld voor deze transactie in. |
| [Memo](../../aspose.finance.ofx/statementtransaction/memo) { get; set; } | Krijgt of stelt de extra informatie in. |
| [Name](../../aspose.finance.ofx/statementtransaction/name) { get; set; } | Krijgt of stelt de naam van de begunstigde of de beschrijving van de transactie in. |
| [OriginCurrency](../../aspose.finance.ofx/statementtransaction/origincurrency) { get; set; } | Haalt of stelt de oorsprong van [`Currency`](./currency) in. |
| [Payee](../../aspose.finance.ofx/statementtransaction/payee) { get; set; } | Haalt op of stelt de [`Payee`](./payee) in. |
| [PayeeId](../../aspose.finance.ofx/statementtransaction/payeeid) { get; set; } | Haalt op of stelt de begunstigde-identificatie in indien beschikbaar. |
| [PostedDate](../../aspose.finance.ofx/statementtransaction/posteddate) { get; set; } | Krijgt of stelt de datum waarop de transactie op de rekening werd geboekt in. |
| [ReferenceNumber](../../aspose.finance.ofx/statementtransaction/referencenumber) { get; set; } | Haalt het referentienummer op of stelt het in dat de transactie uniek identificeert. |
| [ServerTransactionId](../../aspose.finance.ofx/statementtransaction/servertransactionid) { get; set; } | Haalt de door de server toegewezen transactie-ID op of stelt deze in. |
| [StandardIndustrialCode](../../aspose.finance.ofx/statementtransaction/standardindustrialcode) { get; set; } | Haalt op of stelt de Standard Industrial Code in. |
| [TransactionAmount](../../aspose.finance.ofx/statementtransaction/transactionamount) { get; set; } | Haalt het transactiebedrag op of stelt dit in. |
| [TransactionType](../../aspose.finance.ofx/statementtransaction/transactiontype) { get; set; } | Haalt op of stelt het transactie-type in. |
| [UserDate](../../aspose.finance.ofx/statementtransaction/userdate) { get; set; } | Haalt de datum op waarop de gebruiker de transactie heeft gestart, indien bekend, of stelt deze in. |

### Zie ook

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
