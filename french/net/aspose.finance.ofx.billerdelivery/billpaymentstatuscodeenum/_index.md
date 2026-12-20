---
title: "BillPaymentStatusCodeEnum"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Énumération des codes d'état du paiement de facture."
type: docs
weight: 1440
url: /fr/net/aspose.finance.ofx.billerdelivery/billpaymentstatuscodeenum/
---
## BillPaymentStatusCodeEnum enumeration

Énumération des codes d'état du paiement de facture.

```csharp
public enum BillPaymentStatusCodeEnum
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| PAIDOUTOFBAND | `0` | Un paiement a été initié pour cette facture via un mécanisme qui ne rapporte pas le statut via OFX. Ce statut est destiné à indiquer que le client a payé le facturier directement en espèces ou par chèque, ou a initié un paiement électronique par un mécanisme qui ne rapporte pas le statut du paiement via OFX. |
| AUTOPAY | `1` | Le facturier ou le fournisseur de services initiera le paiement sur la base d'une préautorisation du client, généralement une instruction « valable jusqu'à annulation » sans date de fin définie. Aux États‑Unis, cela est souvent mis en œuvre à l'aide d'un débit ACH préautorisé récurrent, bien que certains facturiers offrent un paiement automatique préautorisé par carte de crédit. Des exemples incluent des déductions mensuelles pour couvrir un prêt hypothécaire, des paiements réguliers d'un compte courant vers une carte de crédit, et le Service de Paiement Automatique (APS) proposé par de nombreuses compagnies d'utilité. Comme NONE, cela peut être le statut de paiement initial de la facture. |
| CANCELLED | `2` | Le client a annulé le paiement qui avait été programmé auparavant. |
| UNPAYABLE | `3` | Aucun des instruments de paiement autorisés pour cette facture n'est pris en charge par le fournisseur de paiement. Ceci est destiné à être utilisé lorsque la facture restreint le paiement à un sous‑ensemble des instruments de paiement autorisés dans l'entrée du répertoire du facturier. Cela pourrait se produire si le fournisseur de paiement ou le facturier a modifié les types d'instruments de paiement pris en charge après l'inscription et l'activation du compte. |
| NONE | `4` | Il n'y a aucun paiement programmé, et aucun n'a été effectué pour cette facture. Cela peut être le statut de paiement initial d'une facture. |
| SCHEDULED | `5` | Un paiement a été programmé, mais n'a pas encore été traité pour cette facture. |
| PROCESSED | `6` | Le paiement a été traité pour cette facture et ne peut plus être annulé. |
| POSTED | `7` | Le facturier a enregistré le paiement pour cette facture. |

### Voir aussi

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
