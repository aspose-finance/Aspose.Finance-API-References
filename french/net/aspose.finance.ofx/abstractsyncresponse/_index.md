---
title: "AbstractSyncResponse"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Classe de base abstraite des classes liées aux réponses de synchronisation"
type: docs
weight: 110
url: /fr/net/aspose.finance.ofx/abstractsyncresponse/
---
## AbstractSyncResponse class

Classe de base abstraite des classes liées aux réponses de synchronisation

```csharp
public class AbstractSyncResponse : AbstractResponse
```

## Propriétés

| Nom | Description |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Oui si le jeton dans la requête de synchronisation est plus ancien que la première entrée de la table d'historique du serveur. Dans ce cas, certaines réponses ont été perdues. Non si le jeton dans la requête de synchronisation est plus récent ou correspond à un jeton de la table d'historique du serveur. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Obtient ou définit le nouveau jeton de synchronisation. |

### Voir aussi

* class [AbstractResponse](../abstractresponse)
* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
