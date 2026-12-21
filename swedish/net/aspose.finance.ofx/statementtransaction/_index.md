---
title: "StatementTransaction"
second_title: "Aspose.Finance för .NET API-referens"
description: "Denna klass beskriver en enskild transaktion. Den identifierar transaktionens typ och datumet den bokfördes. Klassen kan också tillhandahålla ytterligare information för att hjälpa kunden att känna igen transaktionen, checknummer, mottagarens namn och memo. Transaktionen kan ha en Standard Industrial Code som en klient kan använda för att kategorisera transaktionen."
type: docs
weight: 5730
url: /sv/net/aspose.finance.ofx/statementtransaction/
---
## StatementTransaction class

Denna klass beskriver en enskild transaktion. Den identifierar transaktionstypen och datumet då den bokfördes. Klassen kan också tillhandahålla ytterligare information för att hjälpa kunden att känna igen transaktionen: checknummer, mottagarens namn och memo. Transaktionen kan ha en Standard Industrial Code som en klient kan använda för att kategorisera transaktionen.

```csharp
public class StatementTransaction
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [StatementTransaction](statementtransaction)() | Initierar en ny instans av [`StatementTransaction`](../statementtransaction) klass. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [AccountTo](../../aspose.finance.ofx/statementtransaction/accountto) { get; set; } | Hämtar eller anger tillkontot, [`BankAccount`](../bankaccount) eller [`CreditCardAccount`](../creditcardaccount). |
| [AvailableDate](../../aspose.finance.ofx/statementtransaction/availabledate) { get; set; } | Hämtar eller anger datumet då medel är tillgängliga (värdedatum). |
| [CheckNumber](../../aspose.finance.ofx/statementtransaction/checknumber) { get; set; } | Hämtar eller anger checknumret. |
| [CorrectFinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/correctfinancialinstitutiontransactionid) { get; set; } | Hämtar eller anger det korrigerade transaktions-ID:t. Om det finns, FinancialInstitutionTransactionId för en tidigare skickad transaktion som korrigeras av denna post. |
| [CorrectiveAction](../../aspose.finance.ofx/statementtransaction/correctiveaction) { get; set; } | Hämtar eller anger korrigerande åtgärd. |
| [Currency](../../aspose.finance.ofx/statementtransaction/currency) { get; set; } | Hämtar eller anger [`Currency`](./currency). |
| [ExtendedName](../../aspose.finance.ofx/statementtransaction/extendedname) { get; set; } | Hämtar eller anger det utökade namnet på mottagaren eller transaktionsbeskrivning. |
| [FinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/financialinstitutiontransactionid) { get; set; } | Hämtar eller anger transaktions‑ID:t utfärdat av den finansiella institutionen. |
| [ImageDatas](../../aspose.finance.ofx/statementtransaction/imagedatas) { get; set; } | Hämtar eller anger samlingen av [`ImageData`](../imagedata). |
| [Investment401kSource](../../aspose.finance.ofx/statementtransaction/investment401ksource) { get; set; } | Hämtar eller anger källan till kontanter för denna transaktion. |
| [Memo](../../aspose.finance.ofx/statementtransaction/memo) { get; set; } | Hämtar eller anger extra information. |
| [Name](../../aspose.finance.ofx/statementtransaction/name) { get; set; } | Hämtar eller anger namnet på mottagaren eller beskrivningen av transaktionen. |
| [OriginCurrency](../../aspose.finance.ofx/statementtransaction/origincurrency) { get; set; } | Hämtar eller anger ursprunget [`Currency`](./currency). |
| [Payee](../../aspose.finance.ofx/statementtransaction/payee) { get; set; } | Hämtar eller anger [`Payee`](./payee). |
| [PayeeId](../../aspose.finance.ofx/statementtransaction/payeeid) { get; set; } | Hämtar eller anger mottagarens identifierare om den finns. |
| [PostedDate](../../aspose.finance.ofx/statementtransaction/posteddate) { get; set; } | Hämtar eller anger datumet då transaktionen bokfördes på kontot. |
| [ReferenceNumber](../../aspose.finance.ofx/statementtransaction/referencenumber) { get; set; } | Hämtar eller anger referensnumret som unikt identifierar transaktionen. |
| [ServerTransactionId](../../aspose.finance.ofx/statementtransaction/servertransactionid) { get; set; } | Hämtar eller anger servertilldelat transaktions-ID. |
| [StandardIndustrialCode](../../aspose.finance.ofx/statementtransaction/standardindustrialcode) { get; set; } | Hämtar eller anger Standard Industrial Code. |
| [TransactionAmount](../../aspose.finance.ofx/statementtransaction/transactionamount) { get; set; } | Hämtar eller anger transaktionsbeloppet. |
| [TransactionType](../../aspose.finance.ofx/statementtransaction/transactiontype) { get; set; } | Hämtar eller anger transaktionstypen. |
| [UserDate](../../aspose.finance.ofx/statementtransaction/userdate) { get; set; } | Hämtar eller anger datumet då användaren initierade transaktionen, om känt. |

### Se även

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
