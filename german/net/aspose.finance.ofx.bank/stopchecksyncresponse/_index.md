---
title: "StopCheckSyncResponse"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Stopp-Check-Synchronisierungsantwortklasse."
type: docs
weight: 750
url: /de/net/aspose.finance.ofx.bank/stopchecksyncresponse/
---
## StopCheckSyncResponse class

Stopp-Check-Synchronisierungsantwortklasse.

```csharp
public class StopCheckSyncResponse : AbstractSyncResponse
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [StopCheckSyncResponse](stopchecksyncresponse)() | Initialisiert eine neue Instanz der Klasse [`StopCheckSyncResponse`](../stopchecksyncresponse). |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [BankAccountFrom](../../aspose.finance.ofx.bank/stopchecksyncresponse/bankaccountfrom) { get; set; } | Liest oder setzt den Absender von [`BankAccount`](../../aspose.finance.ofx/bankaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja, wenn das Token in der Synchronisationsanfrage älter ist als der früheste Eintrag in der Historientabelle des Servers. In diesem Fall wurden einige Antworten verloren. Nein, wenn das Token in der Synchronisationsanfrage neuer ist oder mit einem Token in der Historientabelle des Servers übereinstimmt. |
| [OfxExtension](../../aspose.finance.ofx.bank/stopchecksyncresponse/ofxextension) { get; set; } | Liest oder setzt den [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [StopCheckTransactionResponses](../../aspose.finance.ofx.bank/stopchecksyncresponse/stopchecktransactionresponses) { get; set; } | Liest oder setzt die Sammlung von [`StopCheckTransactionResponse`](../stopchecktransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Liest oder setzt das neue Synchronisationstoken. |

### Siehe auch

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
