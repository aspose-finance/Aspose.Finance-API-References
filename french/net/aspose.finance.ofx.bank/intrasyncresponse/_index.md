---
title: "IntraSyncResponse"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Classe de réponse de synchronisation de transaction intrabancaire."
type: docs
weight: 500
url: /fr/net/aspose.finance.ofx.bank/intrasyncresponse/
---
## IntraSyncResponse class

Classe de réponse de synchronisation de transaction intrabancaire.

```csharp
public class IntraSyncResponse : AbstractSyncResponse
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [IntraSyncResponse](intrasyncresponse)() | Initialise une nouvelle instance de la classe [`IntraSyncResponse`](../intrasyncresponse). |

## Propriétés

| Nom | Description |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/intrasyncresponse/accountfrom) { get; set; } | Obtient ou définit le type de [`BankAccount`](../../aspose.finance.ofx/bankaccount) ou de [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) ou de [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [IntraTransactionResponses](../../aspose.finance.ofx.bank/intrasyncresponse/intratransactionresponses) { get; set; } | Obtient ou définit la collection de [`IntraTransactionResponse`](../intratransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Oui si le jeton dans la requête de synchronisation est plus ancien que la première entrée de la table d'historique du serveur. Dans ce cas, certaines réponses ont été perdues. Non si le jeton dans la requête de synchronisation est plus récent ou correspond à un jeton de la table d'historique du serveur. |
| [OfxExtension](../../aspose.finance.ofx.bank/intrasyncresponse/ofxextension) { get; set; } | Obtient ou définit le [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Obtient ou définit le nouveau jeton de synchronisation. |

### Voir aussi

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
