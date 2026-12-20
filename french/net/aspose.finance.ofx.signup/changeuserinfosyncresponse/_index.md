---
title: "ChangeUserInfoSyncResponse"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Classe de réponse de synchronisation de modification des informations utilisateur."
type: docs
weight: 5600
url: /fr/net/aspose.finance.ofx.signup/changeuserinfosyncresponse/
---
## ChangeUserInfoSyncResponse class

Classe de réponse de synchronisation de modification des informations utilisateur.

```csharp
public class ChangeUserInfoSyncResponse : AbstractSyncResponse
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [ChangeUserInfoSyncResponse](changeuserinfosyncresponse)() | Initialise une nouvelle instance de la classe [`ChangeUserInfoSyncResponse`](../changeuserinfosyncresponse). |

## Propriétés

| Nom | Description |
| --- | --- |
| [ChangeUserInfoTransactionResponses](../../aspose.finance.ofx.signup/changeuserinfosyncresponse/changeuserinfotransactionresponses) { get; set; } | Obtient ou définit la collection de [`ChangeUserInfoTransactionResponse`](../changeuserinfotransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Oui si le jeton dans la requête de synchronisation est plus ancien que la première entrée de la table d'historique du serveur. Dans ce cas, certaines réponses ont été perdues. Non si le jeton dans la requête de synchronisation est plus récent ou correspond à un jeton de la table d'historique du serveur. |
| [OfxExtension](../../aspose.finance.ofx.signup/changeuserinfosyncresponse/ofxextension) { get; set; } | Obtient ou définit le [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Obtient ou définit le nouveau jeton de synchronisation. |

### Voir aussi

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Signup](../../aspose.finance.ofx.signup)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
