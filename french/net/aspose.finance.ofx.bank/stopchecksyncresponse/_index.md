---
title: "StopCheckSyncResponse"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Classe de réponse de synchronisation de Stop Check."
type: docs
weight: 750
url: /fr/net/aspose.finance.ofx.bank/stopchecksyncresponse/
---
## StopCheckSyncResponse class

Classe de réponse de synchronisation de Stop Check.

```csharp
public class StopCheckSyncResponse : AbstractSyncResponse
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [StopCheckSyncResponse](stopchecksyncresponse)() | Initialise une nouvelle instance de la classe [`StopCheckSyncResponse`](../stopchecksyncresponse). |

## Propriétés

| Nom | Description |
| --- | --- |
| [BankAccountFrom](../../aspose.finance.ofx.bank/stopchecksyncresponse/bankaccountfrom) { get; set; } | Obtient ou définit le champ from de [`BankAccount`](../../aspose.finance.ofx/bankaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Oui si le jeton dans la requête de synchronisation est plus ancien que la première entrée de la table d'historique du serveur. Dans ce cas, certaines réponses ont été perdues. Non si le jeton dans la requête de synchronisation est plus récent ou correspond à un jeton de la table d'historique du serveur. |
| [OfxExtension](../../aspose.finance.ofx.bank/stopchecksyncresponse/ofxextension) { get; set; } | Obtient ou définit le [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [StopCheckTransactionResponses](../../aspose.finance.ofx.bank/stopchecksyncresponse/stopchecktransactionresponses) { get; set; } | Obtient ou définit la collection de [`StopCheckTransactionResponse`](../stopchecktransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Obtient ou définit le nouveau jeton de synchronisation. |

### Voir aussi

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
