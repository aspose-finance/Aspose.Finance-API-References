---
title: "BankMailSyncResponse"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Bank e-mail synchronisatieresponsklasse."
type: docs
weight: 340
url: /nl/net/aspose.finance.ofx.bank/bankmailsyncresponse/
---
## BankMailSyncResponse class

Bank e-mail synchronisatieresponsklasse.

```csharp
public class BankMailSyncResponse : AbstractSyncResponse
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [BankMailSyncResponse](bankmailsyncresponse)() | Initialiseert een nieuw exemplaar van de [`BankMailSyncResponse`](../bankmailsyncresponse) klasse. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/bankmailsyncresponse/accountfrom) { get; set; } | Geeft of stelt de from in van [`BankAccount`](../../aspose.finance.ofx/bankaccount) of [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount). |
| [BankMailTransactionResponses](../../aspose.finance.ofx.bank/bankmailsyncresponse/bankmailtransactionresponses) { get; set; } | Geeft of stelt de collectie van [`BankMailTransactionResponse`](../bankmailtransactionresponse) in. |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja als het token in het synchronisatieverzoek ouder is dan de vroegste invoer in de historietabel van de server. In dit geval zijn sommige reacties verloren gegaan. Nee als het token in het synchronisatieverzoek nieuwer is dan of overeenkomt met een token in de historietabel van de server. |
| [OfxExtension](../../aspose.finance.ofx.bank/bankmailsyncresponse/ofxextension) { get; set; } | Haalt op of stelt de [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) in. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Haalt op of stelt het nieuwe synchronisatietoken in. |

### Zie ook

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
