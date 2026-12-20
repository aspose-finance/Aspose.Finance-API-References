---
title: "InterSyncResponse"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Klasse für die Antwort zur Synchronisierung von Interbank-Transaktionen."
type: docs
weight: 2470
url: /de/net/aspose.finance.ofx.intertransfer/intersyncresponse/
---
## InterSyncResponse class

Klasse für die Antwort zur Synchronisierung von Interbank-Transaktionen.

```csharp
public class InterSyncResponse : AbstractSyncResponse
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [InterSyncResponse](intersyncresponse)() | Initialisiert eine neue Instanz der Klasse [`InterSyncResponse`](../intersyncresponse). |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.intertransfer/intersyncresponse/accountfrom) { get; set; } | Ruft den Wert ab oder legt ihn fest, die Quelle von [`BankAccount`](../../aspose.finance.ofx/bankaccount) oder [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) oder [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [InterTransactionResponses](../../aspose.finance.ofx.intertransfer/intersyncresponse/intertransactionresponses) { get; set; } | Liest oder setzt die Sammlung von [`InterTransactionResponse`](../intertransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja, wenn das Token in der Synchronisationsanfrage älter ist als der früheste Eintrag in der Historientabelle des Servers. In diesem Fall wurden einige Antworten verloren. Nein, wenn das Token in der Synchronisationsanfrage neuer ist oder mit einem Token in der Historientabelle des Servers übereinstimmt. |
| [OfxExtension](../../aspose.finance.ofx.intertransfer/intersyncresponse/ofxextension) { get; set; } | Liest oder setzt den [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Liest oder setzt das neue Synchronisationstoken. |

### Siehe auch

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.InterTransfer](../../aspose.finance.ofx.intertransfer)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
