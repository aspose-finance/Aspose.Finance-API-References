---
title: "IntraSyncResponse"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Intrabanktransactie synchronisatieresponsklasse."
type: docs
weight: 500
url: /nl/net/aspose.finance.ofx.bank/intrasyncresponse/
---
## IntraSyncResponse class

Intrabanktransactie synchronisatieresponsklasse.

```csharp
public class IntraSyncResponse : AbstractSyncResponse
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [IntraSyncResponse](intrasyncresponse)() | Initialiseert een nieuw exemplaar van de [`IntraSyncResponse`](../intrasyncresponse) klasse. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/intrasyncresponse/accountfrom) { get; set; } | Haalt op of stelt de bron van [`BankAccount`](../../aspose.finance.ofx/bankaccount) of [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) of [`LoanAccount`](../../aspose.finance.ofx/loanaccount) in. |
| [IntraTransactionResponses](../../aspose.finance.ofx.bank/intrasyncresponse/intratransactionresponses) { get; set; } | Haalt op of stelt de collectie van [`IntraTransactionResponse`](../intratransactionresponse) in. |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja als het token in het synchronisatieverzoek ouder is dan de vroegste invoer in de historietabel van de server. In dit geval zijn sommige reacties verloren gegaan. Nee als het token in het synchronisatieverzoek nieuwer is dan of overeenkomt met een token in de historietabel van de server. |
| [OfxExtension](../../aspose.finance.ofx.bank/intrasyncresponse/ofxextension) { get; set; } | Haalt op of stelt de [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) in. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Haalt op of stelt het nieuwe synchronisatietoken in. |

### Zie ook

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
