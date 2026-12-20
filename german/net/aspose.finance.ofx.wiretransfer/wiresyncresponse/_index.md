---
title: "WireSyncResponse"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Wire‑Transaktions‑Synchronisations‑Antwort‑Klasse."
type: docs
weight: 6440
url: /de/net/aspose.finance.ofx.wiretransfer/wiresyncresponse/
---
## WireSyncResponse class

Wire‑Transaktions‑Synchronisations‑Antwort‑Klasse.

```csharp
public class WireSyncResponse : AbstractSyncResponse
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [WireSyncResponse](wiresyncresponse)() | Initialisiert eine neue Instanz der Klasse [`WireSyncResponse`](../wiresyncresponse). |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [BankAccountFrom](../../aspose.finance.ofx.wiretransfer/wiresyncresponse/bankaccountfrom) { get; set; } | Liest oder setzt den Absender von [`BankAccount`](../../aspose.finance.ofx/bankaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja, wenn das Token in der Synchronisationsanfrage älter ist als der früheste Eintrag in der Historientabelle des Servers. In diesem Fall wurden einige Antworten verloren. Nein, wenn das Token in der Synchronisationsanfrage neuer ist oder mit einem Token in der Historientabelle des Servers übereinstimmt. |
| [OfxExtension](../../aspose.finance.ofx.wiretransfer/wiresyncresponse/ofxextension) { get; set; } | Liest oder setzt den [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Liest oder setzt das neue Synchronisationstoken. |
| [WireTransactionResponses](../../aspose.finance.ofx.wiretransfer/wiresyncresponse/wiretransactionresponses) { get; set; } | Liest oder setzt die Sammlung von [`WireTransactionResponse`](../wiretransactionresponse). |

### Siehe auch

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.WireTransfer](../../aspose.finance.ofx.wiretransfer)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
