---
title: "RecurringPaymentSyncResponse"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Klasse voor terugkerende betalingssynchronisatie-respons."
type: docs
weight: 1350
url: /nl/net/aspose.finance.ofx.billpay/recurringpaymentsyncresponse/
---
## RecurringPaymentSyncResponse class

Klasse voor terugkerende betalingssynchronisatie-respons.

```csharp
public class RecurringPaymentSyncResponse : AbstractSyncResponse
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [RecurringPaymentSyncResponse](recurringpaymentsyncresponse)() | Initialiseert een nieuw exemplaar van de klasse [`RecurringPaymentSyncResponse`](../recurringpaymentsyncresponse). |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [BankAccountFrom](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/bankaccountfrom) { get; set; } | Haalt op of stelt de afzender van [`BankAccount`](../../aspose.finance.ofx/bankaccount) in. |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja als het token in het synchronisatieverzoek ouder is dan de vroegste invoer in de historietabel van de server. In dit geval zijn sommige reacties verloren gegaan. Nee als het token in het synchronisatieverzoek nieuwer is dan of overeenkomt met een token in de historietabel van de server. |
| [OfxExtension](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/ofxextension) { get; set; } | Haalt op of stelt de [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) in. |
| [RecurringPaymentTransactionResponses](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/recurringpaymenttransactionresponses) { get; set; } | Haalt de verzameling van [`RecurringPaymentTransactionResponse`](../recurringpaymenttransactionresponse) op of stelt deze in. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Haalt op of stelt het nieuwe synchronisatietoken in. |

### Zie ook

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
