---
title: "MailSyncResponse"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "E‑Mail‑Synchronisations‑Antwortklasse."
type: docs
weight: 2190
url: /de/net/aspose.finance.ofx.email/mailsyncresponse/
---
## MailSyncResponse class

E‑Mail‑Synchronisations‑Antwortklasse.

```csharp
public class MailSyncResponse : AbstractSyncResponse
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [MailSyncResponse](mailsyncresponse)() | Initialisiert eine neue Instanz der Klasse [`MailSyncResponse`](../mailsyncresponse). |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja, wenn das Token in der Synchronisationsanfrage älter ist als der früheste Eintrag in der Historientabelle des Servers. In diesem Fall wurden einige Antworten verloren. Nein, wenn das Token in der Synchronisationsanfrage neuer ist oder mit einem Token in der Historientabelle des Servers übereinstimmt. |
| [MailTransactionResponses](../../aspose.finance.ofx.email/mailsyncresponse/mailtransactionresponses) { get; set; } | Liest oder setzt die Sammlung von [`MailTransactionResponse`](../mailtransactionresponse). |
| [OfxExtension](../../aspose.finance.ofx.email/mailsyncresponse/ofxextension) { get; set; } | Liest oder setzt den [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Liest oder setzt das neue Synchronisationstoken. |

### Siehe auch

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Email](../../aspose.finance.ofx.email)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
