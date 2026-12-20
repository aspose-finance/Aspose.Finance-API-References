---
title: "BankMailSyncRequest"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Classe de requête de synchronisation du courrier bancaire."
type: docs
weight: 330
url: /fr/net/aspose.finance.ofx.bank/bankmailsyncrequest/
---
## BankMailSyncRequest class

Classe de requête de synchronisation du courrier bancaire.

```csharp
public class BankMailSyncRequest : AbstractSyncRequest
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [BankMailSyncRequest](bankmailsyncrequest)() | Initialise une nouvelle instance de la classe [`BankMailSyncRequest`](../bankmailsyncrequest). |

## Propriétés

| Nom | Description |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/bankmailsyncrequest/accountfrom) { get; set; } | Obtient ou définit le from de [`BankAccount`](../../aspose.finance.ofx/bankaccount) ou [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount). |
| [BankMailTransactionRequests](../../aspose.finance.ofx.bank/bankmailsyncrequest/bankmailtransactionrequests) { get; set; } | Obtient ou définit la collection de [`BankMailTransactionRequest`](../bankmailtransactionrequest). |
| [IncludeImages](../../aspose.finance.ofx.bank/bankmailsyncrequest/includeimages) { get; set; } | Vrai si le client accepte les courriels avec des images dans le corps du message. Faux si le client n'accepte pas les courriels avec des images dans le corps du message. |
| [OfxExtension](../../aspose.finance.ofx.bank/bankmailsyncrequest/ofxextension) { get; set; } | Obtient ou définit le [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Refresh](../../aspose.finance.ofx/abstractsyncrequest/refresh) { get; set; } | Obtient ou définit si la requête de rafraîchissement de l'état actuel est demandée. |
| [RejectIfMisssing](../../aspose.finance.ofx/abstractsyncrequest/rejectifmisssing) { get; set; } | Si oui, ne pas traiter les requêtes si le jeton client est périmé. |
| [Token](../../aspose.finance.ofx/abstractsyncrequest/token) { get; set; } | Obtient ou définit le jeton. |
| [TokenOnly](../../aspose.finance.ofx/abstractsyncrequest/tokenonly) { get; set; } | Obtient ou définit si la requête ne concerne que le jeton actuel sans l'historique. |
| [UseHtml](../../aspose.finance.ofx.bank/bankmailsyncrequest/usehtml) { get; set; } | Vrai si le client veut une réponse HTML, Faux si le client veut du texte brut. |

### Voir aussi

* class [AbstractSyncRequest](../../aspose.finance.ofx/abstractsyncrequest)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
