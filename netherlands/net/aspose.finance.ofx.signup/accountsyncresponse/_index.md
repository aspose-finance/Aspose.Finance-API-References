---
title: "AccountSyncResponse"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Service-activatie-synchronisatie-responsklasse."
type: docs
weight: 5540
url: /nl/net/aspose.finance.ofx.signup/accountsyncresponse/
---
## AccountSyncResponse class

Service-activatie-synchronisatie-responsklasse.

```csharp
public class AccountSyncResponse : AbstractSyncResponse
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [AccountSyncResponse](accountsyncresponse)() | Initialiseert een nieuw exemplaar van de klasse [`AccountSyncResponse`](../accountsyncresponse). |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [AccountTransactionResponses](../../aspose.finance.ofx.signup/accountsyncresponse/accounttransactionresponses) { get; set; } | Haalt de collectie van [`AccountTransactionResponse`](../accounttransactionresponse) op of stelt deze in. |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja als het token in het synchronisatieverzoek ouder is dan de vroegste invoer in de historietabel van de server. In dit geval zijn sommige reacties verloren gegaan. Nee als het token in het synchronisatieverzoek nieuwer is dan of overeenkomt met een token in de historietabel van de server. |
| [OfxExtension](../../aspose.finance.ofx.signup/accountsyncresponse/ofxextension) { get; set; } | Haalt op of stelt de [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) in. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Haalt op of stelt het nieuwe synchronisatietoken in. |

### Zie ook

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Signup](../../aspose.finance.ofx.signup)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
