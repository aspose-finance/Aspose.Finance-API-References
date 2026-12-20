---
title: "InterSyncResponse"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Classe de réponse de synchronisation de transaction interbancaire."
type: docs
weight: 2470
url: /fr/net/aspose.finance.ofx.intertransfer/intersyncresponse/
---
## InterSyncResponse class

Classe de réponse de synchronisation de transaction interbancaire.

```csharp
public class InterSyncResponse : AbstractSyncResponse
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [InterSyncResponse](intersyncresponse)() | Initialise une nouvelle instance de la classe [`InterSyncResponse`](../intersyncresponse). |

## Propriétés

| Nom | Description |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.intertransfer/intersyncresponse/accountfrom) { get; set; } | Obtient ou définit le type de [`BankAccount`](../../aspose.finance.ofx/bankaccount) ou de [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) ou de [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [InterTransactionResponses](../../aspose.finance.ofx.intertransfer/intersyncresponse/intertransactionresponses) { get; set; } | Obtient ou définit la collection de [`InterTransactionResponse`](../intertransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Oui si le jeton dans la requête de synchronisation est plus ancien que la première entrée de la table d'historique du serveur. Dans ce cas, certaines réponses ont été perdues. Non si le jeton dans la requête de synchronisation est plus récent ou correspond à un jeton de la table d'historique du serveur. |
| [OfxExtension](../../aspose.finance.ofx.intertransfer/intersyncresponse/ofxextension) { get; set; } | Obtient ou définit le [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Obtient ou définit le nouveau jeton de synchronisation. |

### Voir aussi

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.InterTransfer](../../aspose.finance.ofx.intertransfer)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
