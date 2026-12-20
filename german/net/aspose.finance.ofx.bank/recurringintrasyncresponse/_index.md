---
title: "RecurringIntraSyncResponse"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Wiederkehrende intrabank Transaktionssynchronisierungsantwortklasse."
type: docs
weight: 600
url: /de/net/aspose.finance.ofx.bank/recurringintrasyncresponse/
---
## RecurringIntraSyncResponse class

Wiederkehrende intrabank Transaktionssynchronisierungsantwortklasse.

```csharp
public class RecurringIntraSyncResponse : AbstractSyncResponse
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [RecurringIntraSyncResponse](recurringintrasyncresponse)() | Initialisiert eine neue Instanz der Klasse [`RecurringIntraSyncResponse`](../recurringintrasyncresponse). |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/recurringintrasyncresponse/accountfrom) { get; set; } | Ruft den Wert ab oder legt ihn fest, die Quelle von [`BankAccount`](../../aspose.finance.ofx/bankaccount) oder [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) oder [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja, wenn das Token in der Synchronisationsanfrage älter ist als der früheste Eintrag in der Historientabelle des Servers. In diesem Fall wurden einige Antworten verloren. Nein, wenn das Token in der Synchronisationsanfrage neuer ist oder mit einem Token in der Historientabelle des Servers übereinstimmt. |
| [OfxExtension](../../aspose.finance.ofx.bank/recurringintrasyncresponse/ofxextension) { get; set; } | Liest oder setzt den [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [RecurringIntraTransactionResponses](../../aspose.finance.ofx.bank/recurringintrasyncresponse/recurringintratransactionresponses) { get; set; } | Liest oder setzt die Sammlung von [`RecurringIntraTransactionResponse`](../recurringintratransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Liest oder setzt das neue Synchronisationstoken. |

### Siehe auch

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
