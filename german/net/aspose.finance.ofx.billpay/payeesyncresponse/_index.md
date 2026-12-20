---
title: "PayeeSyncResponse"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Payee‑Listen‑Synchronisations‑Antwort‑Klasse."
type: docs
weight: 1020
url: /de/net/aspose.finance.ofx.billpay/payeesyncresponse/
---
## PayeeSyncResponse class

Payee‑Listen‑Synchronisations‑Antwort‑Klasse.

```csharp
public class PayeeSyncResponse : AbstractSyncResponse
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [PayeeSyncResponse](payeesyncresponse)() | Initialisiert eine neue Instanz der Klasse [`PayeeSyncResponse`](../payeesyncresponse). |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja, wenn das Token in der Synchronisationsanfrage älter ist als der früheste Eintrag in der Historientabelle des Servers. In diesem Fall wurden einige Antworten verloren. Nein, wenn das Token in der Synchronisationsanfrage neuer ist oder mit einem Token in der Historientabelle des Servers übereinstimmt. |
| [OfxExtension](../../aspose.finance.ofx.billpay/payeesyncresponse/ofxextension) { get; set; } | Liest oder setzt den [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [PayeeTransactionResponses](../../aspose.finance.ofx.billpay/payeesyncresponse/payeetransactionresponses) { get; set; } | Liest oder setzt die Sammlung von [`PayeeTransactionResponse`](../payeetransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Liest oder setzt das neue Synchronisationstoken. |

### Siehe auch

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
