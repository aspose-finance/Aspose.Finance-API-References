---
title: "PayeeSyncResponse"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Classe de réponse de synchronisation de la liste des bénéficiaires."
type: docs
weight: 1020
url: /fr/net/aspose.finance.ofx.billpay/payeesyncresponse/
---
## PayeeSyncResponse class

Classe de réponse de synchronisation de la liste des bénéficiaires.

```csharp
public class PayeeSyncResponse : AbstractSyncResponse
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [PayeeSyncResponse](payeesyncresponse)() | Initialise une nouvelle instance de la classe [`PayeeSyncResponse`](../payeesyncresponse). |

## Propriétés

| Nom | Description |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Oui si le jeton dans la requête de synchronisation est plus ancien que la première entrée de la table d'historique du serveur. Dans ce cas, certaines réponses ont été perdues. Non si le jeton dans la requête de synchronisation est plus récent ou correspond à un jeton de la table d'historique du serveur. |
| [OfxExtension](../../aspose.finance.ofx.billpay/payeesyncresponse/ofxextension) { get; set; } | Obtient ou définit le [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [PayeeTransactionResponses](../../aspose.finance.ofx.billpay/payeesyncresponse/payeetransactionresponses) { get; set; } | Obtient ou définit la collection de [`PayeeTransactionResponse`](../payeetransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Obtient ou définit le nouveau jeton de synchronisation. |

### Voir aussi

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
