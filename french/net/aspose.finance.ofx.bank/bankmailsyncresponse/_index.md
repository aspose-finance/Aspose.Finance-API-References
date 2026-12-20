---
title: "BankMailSyncResponse"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Classe de réponse de synchronisation du courrier bancaire."
type: docs
weight: 340
url: /fr/net/aspose.finance.ofx.bank/bankmailsyncresponse/
---
## BankMailSyncResponse class

Classe de réponse de synchronisation du courrier bancaire.

```csharp
public class BankMailSyncResponse : AbstractSyncResponse
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [BankMailSyncResponse](bankmailsyncresponse)() | Initialise une nouvelle instance de la classe [`BankMailSyncResponse`](../bankmailsyncresponse). |

## Propriétés

| Nom | Description |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/bankmailsyncresponse/accountfrom) { get; set; } | Obtient ou définit le from de [`BankAccount`](../../aspose.finance.ofx/bankaccount) ou [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount). |
| [BankMailTransactionResponses](../../aspose.finance.ofx.bank/bankmailsyncresponse/bankmailtransactionresponses) { get; set; } | Obtient ou définit la collection de [`BankMailTransactionResponse`](../bankmailtransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Oui si le jeton dans la requête de synchronisation est plus ancien que la première entrée de la table d'historique du serveur. Dans ce cas, certaines réponses ont été perdues. Non si le jeton dans la requête de synchronisation est plus récent ou correspond à un jeton de la table d'historique du serveur. |
| [OfxExtension](../../aspose.finance.ofx.bank/bankmailsyncresponse/ofxextension) { get; set; } | Obtient ou définit le [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Obtient ou définit le nouveau jeton de synchronisation. |

### Voir aussi

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
