---
title: "RecurringIntraSyncResponse"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Terugkerende intrabanktransactie synchronisatieresponsklasse."
type: docs
weight: 600
url: /nl/net/aspose.finance.ofx.bank/recurringintrasyncresponse/
---
## RecurringIntraSyncResponse class

Terugkerende intrabanktransactie synchronisatieresponsklasse.

```csharp
public class RecurringIntraSyncResponse : AbstractSyncResponse
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [RecurringIntraSyncResponse](recurringintrasyncresponse)() | Initialiseert een nieuw exemplaar van de klasse [`RecurringIntraSyncResponse`](../recurringintrasyncresponse). |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/recurringintrasyncresponse/accountfrom) { get; set; } | Haalt op of stelt de bron van [`BankAccount`](../../aspose.finance.ofx/bankaccount) of [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) of [`LoanAccount`](../../aspose.finance.ofx/loanaccount) in. |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja als het token in het synchronisatieverzoek ouder is dan de vroegste invoer in de historietabel van de server. In dit geval zijn sommige reacties verloren gegaan. Nee als het token in het synchronisatieverzoek nieuwer is dan of overeenkomt met een token in de historietabel van de server. |
| [OfxExtension](../../aspose.finance.ofx.bank/recurringintrasyncresponse/ofxextension) { get; set; } | Haalt op of stelt de [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) in. |
| [RecurringIntraTransactionResponses](../../aspose.finance.ofx.bank/recurringintrasyncresponse/recurringintratransactionresponses) { get; set; } | Haalt op of stelt de collectie van [`RecurringIntraTransactionResponse`](../recurringintratransactionresponse) in. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Haalt op of stelt het nieuwe synchronisatietoken in. |

### Zie ook

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
