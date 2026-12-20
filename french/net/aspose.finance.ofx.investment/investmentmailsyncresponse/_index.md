---
title: "InvestmentMailSyncResponse"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Classe de réponse de synchronisation d'e-mail d'investissement."
type: docs
weight: 3010
url: /fr/net/aspose.finance.ofx.investment/investmentmailsyncresponse/
---
## InvestmentMailSyncResponse class

Classe de réponse de synchronisation d'e-mail d'investissement.

```csharp
public class InvestmentMailSyncResponse : AbstractSyncResponse
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [InvestmentMailSyncResponse](investmentmailsyncresponse)() | Initialise une nouvelle instance de la classe [`InvestmentMailSyncResponse`](../investmentmailsyncresponse). |

## Propriétés

| Nom | Description |
| --- | --- |
| [InvestmentAccountFrom](../../aspose.finance.ofx.investment/investmentmailsyncresponse/investmentaccountfrom) { get; set; } | Obtient ou définit l'origine de [`InvestmentAccount`](../../aspose.finance.ofx/investmentaccount). |
| [InvestmentMailTransactionResponses](../../aspose.finance.ofx.investment/investmentmailsyncresponse/investmentmailtransactionresponses) { get; set; } | Obtient ou définit la collection de [`InvestmentMailTransactionResponse`](../investmentmailtransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Oui si le jeton dans la requête de synchronisation est plus ancien que la première entrée de la table d'historique du serveur. Dans ce cas, certaines réponses ont été perdues. Non si le jeton dans la requête de synchronisation est plus récent ou correspond à un jeton de la table d'historique du serveur. |
| [OfxExtension](../../aspose.finance.ofx.investment/investmentmailsyncresponse/ofxextension) { get; set; } | Obtient ou définit le [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Obtient ou définit le nouveau jeton de synchronisation. |

### Voir aussi

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Investment](../../aspose.finance.ofx.investment)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
