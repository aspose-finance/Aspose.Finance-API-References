---
title: "StatementTransaction"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Diese Klasse beschreibt eine einzelne Transaktion. Sie identifiziert den Typ der Transaktion und das Datum, an dem sie gebucht wurde. Die Klasse kann außerdem zusätzliche Informationen bereitstellen, um dem Kunden zu helfen, die Transaktion, Schecknummer, Zahlungsempfängernamen und Notiz zu erkennen. Die Transaktion kann einen Standard-Industrial-Code haben, den ein Kunde zur Kategorisierung der Transaktion verwenden kann."
type: docs
weight: 5730
url: /de/net/aspose.finance.ofx/statementtransaction/
---
## StatementTransaction class

Diese Klasse beschreibt eine einzelne Transaktion. Sie identifiziert den Typ der Transaktion und das Datum, an dem sie gebucht wurde. Die Klasse kann zudem zusätzliche Informationen bereitstellen, um dem Kunden die Transaktion zuzuordnen: Schecknummer, Zahlungsempfängername und Vermerk. Die Transaktion kann einen Standard-Industrie-Code besitzen, den ein Client zur Kategorisierung der Transaktion verwenden kann.

```csharp
public class StatementTransaction
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [StatementTransaction](statementtransaction)() | Initialisiert eine neue Instanz der Klasse [`StatementTransaction`](../statementtransaction). |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [AccountTo](../../aspose.finance.ofx/statementtransaction/accountto) { get; set; } | Liest oder setzt das Zielkonto, [`BankAccount`](../bankaccount) oder [`CreditCardAccount`](../creditcardaccount). |
| [AvailableDate](../../aspose.finance.ofx/statementtransaction/availabledate) { get; set; } | Liest oder setzt das Datum, an dem Mittel verfügbar sind (Valutadatum). |
| [CheckNumber](../../aspose.finance.ofx/statementtransaction/checknumber) { get; set; } | Liest oder setzt die Schecknummer. |
| [CorrectFinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/correctfinancialinstitutiontransactionid) { get; set; } | Liest oder setzt die korrigierte Transaktions-ID. Falls vorhanden, die FinancialInstitutionTransactionId einer zuvor gesendeten Transaktion, die durch diesen Datensatz korrigiert wird. |
| [CorrectiveAction](../../aspose.finance.ofx/statementtransaction/correctiveaction) { get; set; } | Liest oder setzt die Korrekturmaßnahme. |
| [Currency](../../aspose.finance.ofx/statementtransaction/currency) { get; set; } | Ruft die [`Currency`](./currency) ab oder legt sie fest. |
| [ExtendedName](../../aspose.finance.ofx/statementtransaction/extendedname) { get; set; } | Liest oder setzt den erweiterten Namen des Zahlungsempfängers oder die Beschreibung der Transaktion. |
| [FinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/financialinstitutiontransactionid) { get; set; } | Liest oder setzt die von der Finanzinstitution ausgegebene Transaktions-ID. |
| [ImageDatas](../../aspose.finance.ofx/statementtransaction/imagedatas) { get; set; } | Liest oder setzt die Sammlung von [`ImageData`](../imagedata). |
| [Investment401kSource](../../aspose.finance.ofx/statementtransaction/investment401ksource) { get; set; } | Liest oder setzt die Quelle des Geldes für diese Transaktion. |
| [Memo](../../aspose.finance.ofx/statementtransaction/memo) { get; set; } | Ruft die zusätzlichen Informationen ab oder legt sie fest. |
| [Name](../../aspose.finance.ofx/statementtransaction/name) { get; set; } | Ruft den Namen des Zahlungsempfängers oder die Beschreibung der Transaktion ab oder legt sie fest. |
| [OriginCurrency](../../aspose.finance.ofx/statementtransaction/origincurrency) { get; set; } | Liest oder setzt die Herkunft [`Currency`](./currency). |
| [Payee](../../aspose.finance.ofx/statementtransaction/payee) { get; set; } | Liest oder setzt den [`Payee`](./payee). |
| [PayeeId](../../aspose.finance.ofx/statementtransaction/payeeid) { get; set; } | Liest oder setzt die Kennung des Zahlungsempfängers, falls verfügbar. |
| [PostedDate](../../aspose.finance.ofx/statementtransaction/posteddate) { get; set; } | Ruft das Datum, an dem die Transaktion dem Konto gutgeschrieben wurde, ab oder legt es fest. |
| [ReferenceNumber](../../aspose.finance.ofx/statementtransaction/referencenumber) { get; set; } | Ruft die Referenznummer ab, die die Transaktion eindeutig identifiziert, oder legt sie fest. |
| [ServerTransactionId](../../aspose.finance.ofx/statementtransaction/servertransactionid) { get; set; } | Ruft die vom Server zugewiesene Transaktions-ID ab oder legt sie fest. |
| [StandardIndustrialCode](../../aspose.finance.ofx/statementtransaction/standardindustrialcode) { get; set; } | Liest oder setzt den Standard-Industrial-Code. |
| [TransactionAmount](../../aspose.finance.ofx/statementtransaction/transactionamount) { get; set; } | Ruft den Betrag der Transaktion ab oder legt ihn fest. |
| [TransactionType](../../aspose.finance.ofx/statementtransaction/transactiontype) { get; set; } | Liest oder setzt den Transaktionstyp. |
| [UserDate](../../aspose.finance.ofx/statementtransaction/userdate) { get; set; } | Ruft das Datum ab, an dem der Benutzer die Transaktion initiiert hat, falls bekannt, oder legt es fest. |

### Siehe auch

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
