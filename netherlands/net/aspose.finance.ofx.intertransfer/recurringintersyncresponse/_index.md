---
title: "RecurringInterSyncResponse"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Terugkerende interbank transactiesynchronisatieantwoordklasse."
type: docs
weight: 2570
url: /nl/net/aspose.finance.ofx.intertransfer/recurringintersyncresponse/
---
## RecurringInterSyncResponse class

Terugkerende interbank transactiesynchronisatieantwoordklasse.

```csharp
public class RecurringInterSyncResponse : AbstractSyncResponse
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [RecurringInterSyncResponse](recurringintersyncresponse)() | Initialiseert een nieuw exemplaar van de klasse [`RecurringInterSyncResponse`](../recurringintersyncresponse). |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.intertransfer/recurringintersyncresponse/accountfrom) { get; set; } | Haalt op of stelt de bron van [`BankAccount`](../../aspose.finance.ofx/bankaccount) of [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) of [`LoanAccount`](../../aspose.finance.ofx/loanaccount) in. |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja als het token in het synchronisatieverzoek ouder is dan de vroegste invoer in de historietabel van de server. In dit geval zijn sommige reacties verloren gegaan. Nee als het token in het synchronisatieverzoek nieuwer is dan of overeenkomt met een token in de historietabel van de server. |
| [OfxExtension](../../aspose.finance.ofx.intertransfer/recurringintersyncresponse/ofxextension) { get; set; } | Haalt op of stelt de [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) in. |
| [RecurringInterTransactionResponses](../../aspose.finance.ofx.intertransfer/recurringintersyncresponse/recurringintertransactionresponses) { get; set; } | Haalt de collectie van [`RecurringInterTransactionResponse`](../recurringintertransactionresponse) op of stelt deze in. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Haalt op of stelt het nieuwe synchronisatietoken in. |

### Zie ook

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.InterTransfer](../../aspose.finance.ofx.intertransfer)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
