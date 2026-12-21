---
title: "PayeeSyncResponse"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Payee‑lijst‑synchronisatie‑responsklasse."
type: docs
weight: 1020
url: /nl/net/aspose.finance.ofx.billpay/payeesyncresponse/
---
## PayeeSyncResponse class

Payee‑lijst‑synchronisatie‑responsklasse.

```csharp
public class PayeeSyncResponse : AbstractSyncResponse
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [PayeeSyncResponse](payeesyncresponse)() | Initialiseert een nieuw exemplaar van de klasse [`PayeeSyncResponse`](../payeesyncresponse). |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja als het token in het synchronisatieverzoek ouder is dan de vroegste invoer in de historietabel van de server. In dit geval zijn sommige reacties verloren gegaan. Nee als het token in het synchronisatieverzoek nieuwer is dan of overeenkomt met een token in de historietabel van de server. |
| [OfxExtension](../../aspose.finance.ofx.billpay/payeesyncresponse/ofxextension) { get; set; } | Haalt op of stelt de [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) in. |
| [PayeeTransactionResponses](../../aspose.finance.ofx.billpay/payeesyncresponse/payeetransactionresponses) { get; set; } | Haalt de verzameling van [`PayeeTransactionResponse`](../payeetransactionresponse) op of stelt deze in. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Haalt op of stelt het nieuwe synchronisatietoken in. |

### Zie ook

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
