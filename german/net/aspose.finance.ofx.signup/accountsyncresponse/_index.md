---
title: "AccountSyncResponse"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Klasse für Service-Aktivierungs-Synchronisationsantwort."
type: docs
weight: 5540
url: /de/net/aspose.finance.ofx.signup/accountsyncresponse/
---
## AccountSyncResponse class

Klasse für Service-Aktivierungs-Synchronisationsantwort.

```csharp
public class AccountSyncResponse : AbstractSyncResponse
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [AccountSyncResponse](accountsyncresponse)() | Initialisiert eine neue Instanz der Klasse [`AccountSyncResponse`](../accountsyncresponse). |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [AccountTransactionResponses](../../aspose.finance.ofx.signup/accountsyncresponse/accounttransactionresponses) { get; set; } | Liest oder setzt die Sammlung von [`AccountTransactionResponse`](../accounttransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja, wenn das Token in der Synchronisationsanfrage älter ist als der früheste Eintrag in der Historientabelle des Servers. In diesem Fall wurden einige Antworten verloren. Nein, wenn das Token in der Synchronisationsanfrage neuer ist oder mit einem Token in der Historientabelle des Servers übereinstimmt. |
| [OfxExtension](../../aspose.finance.ofx.signup/accountsyncresponse/ofxextension) { get; set; } | Liest oder setzt den [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Liest oder setzt das neue Synchronisationstoken. |

### Siehe auch

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Signup](../../aspose.finance.ofx.signup)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
