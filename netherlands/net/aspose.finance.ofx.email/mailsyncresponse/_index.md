---
title: "MailSyncResponse"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "E-mail synchronisatie response-klasse."
type: docs
weight: 2190
url: /nl/net/aspose.finance.ofx.email/mailsyncresponse/
---
## MailSyncResponse class

E-mail synchronisatie response-klasse.

```csharp
public class MailSyncResponse : AbstractSyncResponse
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [MailSyncResponse](mailsyncresponse)() | Initialiseert een nieuw exemplaar van de klasse [`MailSyncResponse`](../mailsyncresponse). |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja als het token in het synchronisatieverzoek ouder is dan de vroegste invoer in de historietabel van de server. In dit geval zijn sommige reacties verloren gegaan. Nee als het token in het synchronisatieverzoek nieuwer is dan of overeenkomt met een token in de historietabel van de server. |
| [MailTransactionResponses](../../aspose.finance.ofx.email/mailsyncresponse/mailtransactionresponses) { get; set; } | Haalt of stelt de collectie van [`MailTransactionResponse`](../mailtransactionresponse) in. |
| [OfxExtension](../../aspose.finance.ofx.email/mailsyncresponse/ofxextension) { get; set; } | Haalt op of stelt de [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) in. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Haalt op of stelt het nieuwe synchronisatietoken in. |

### Zie ook

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Email](../../aspose.finance.ofx.email)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
