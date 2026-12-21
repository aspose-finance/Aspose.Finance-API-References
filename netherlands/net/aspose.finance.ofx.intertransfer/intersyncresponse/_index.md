---
title: "InterSyncResponse"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Interbank transactiesynchronisatieantwoordklasse."
type: docs
weight: 2470
url: /nl/net/aspose.finance.ofx.intertransfer/intersyncresponse/
---
## InterSyncResponse class

Interbank transactiesynchronisatieantwoordklasse.

```csharp
public class InterSyncResponse : AbstractSyncResponse
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [InterSyncResponse](intersyncresponse)() | Initialiseert een nieuw exemplaar van de [`InterSyncResponse`](../intersyncresponse) klasse. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.intertransfer/intersyncresponse/accountfrom) { get; set; } | Haalt op of stelt de bron van [`BankAccount`](../../aspose.finance.ofx/bankaccount) of [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) of [`LoanAccount`](../../aspose.finance.ofx/loanaccount) in. |
| [InterTransactionResponses](../../aspose.finance.ofx.intertransfer/intersyncresponse/intertransactionresponses) { get; set; } | Haalt op of stelt de collectie van [`InterTransactionResponse`](../intertransactionresponse) in. |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja als het token in het synchronisatieverzoek ouder is dan de vroegste invoer in de historietabel van de server. In dit geval zijn sommige reacties verloren gegaan. Nee als het token in het synchronisatieverzoek nieuwer is dan of overeenkomt met een token in de historietabel van de server. |
| [OfxExtension](../../aspose.finance.ofx.intertransfer/intersyncresponse/ofxextension) { get; set; } | Haalt op of stelt de [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) in. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Haalt op of stelt het nieuwe synchronisatietoken in. |

### Zie ook

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.InterTransfer](../../aspose.finance.ofx.intertransfer)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
