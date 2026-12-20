---
title: "BillStatusCodeEnum"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Énumération des codes d'état de la facture."
type: docs
weight: 1470
url: /fr/net/aspose.finance.ofx.billerdelivery/billstatuscodeenum/
---
## BillStatusCodeEnum enumeration

Énumération des codes d'état de la facture.

```csharp
public enum BillStatusCodeEnum
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| WITHDRAWN | `0` | L'émetteur ou l'éditeur ne souhaite plus que cette facture soit affichée. |
| UNDELIVERABLE | `1` | Les tentatives de remise de cette facture au consommateur dans les délais ont échoué. Ce statut n'est généralement pas utilisé lors de la présentation d'une facture à un consommateur. Cependant, les notifications utilisant ce statut couvrent de nombreux cas utiles. |
| NEW | `2` | Le serveur n'a pas envoyé la facture au client ou au proxy client. C'est le code d'état initial d'une facture. |
| DELIVERED | `3` | Le serveur a envoyé la facture à un client ou à un proxy client. |
| VIEWED | `4` | Le client a vu la facture. Implique le statut précédent de DELIVERED. |
| RETIRED | `5` | Le client ne souhaite plus voir cette facture. Implique le statut précédent de DELIVERED. |

### Voir aussi

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
