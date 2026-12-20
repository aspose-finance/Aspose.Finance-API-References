---
title: "InterSyncRequest"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Classe de requête de synchronisation de transaction interbancaire."
type: docs
weight: 2460
url: /fr/net/aspose.finance.ofx.intertransfer/intersyncrequest/
---
## InterSyncRequest class

Classe de requête de synchronisation de transaction interbancaire.

```csharp
public class InterSyncRequest : AbstractSyncRequest
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [InterSyncRequest](intersyncrequest)() | Initialise une nouvelle instance de la classe [`InterSyncRequest`](../intersyncrequest). |

## Propriétés

| Nom | Description |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.intertransfer/intersyncrequest/accountfrom) { get; set; } | Obtient ou définit le type de [`BankAccount`](../../aspose.finance.ofx/bankaccount) ou de [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) ou de [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [InterTransactionRequests](../../aspose.finance.ofx.intertransfer/intersyncrequest/intertransactionrequests) { get; set; } | Obtient ou définit la collection de [`InterTransactionRequest`](../intertransactionrequest). |
| [OfxExtension](../../aspose.finance.ofx.intertransfer/intersyncrequest/ofxextension) { get; set; } | Obtient ou définit le [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Refresh](../../aspose.finance.ofx/abstractsyncrequest/refresh) { get; set; } | Obtient ou définit si la requête de rafraîchissement de l'état actuel est demandée. |
| [RejectIfMisssing](../../aspose.finance.ofx/abstractsyncrequest/rejectifmisssing) { get; set; } | Si oui, ne pas traiter les requêtes si le jeton client est périmé. |
| [Token](../../aspose.finance.ofx/abstractsyncrequest/token) { get; set; } | Obtient ou définit le jeton. |
| [TokenOnly](../../aspose.finance.ofx/abstractsyncrequest/tokenonly) { get; set; } | Obtient ou définit si la requête ne concerne que le jeton actuel sans l'historique. |

### Voir aussi

* class [AbstractSyncRequest](../../aspose.finance.ofx/abstractsyncrequest)
* namespace [Aspose.Finance.Ofx.InterTransfer](../../aspose.finance.ofx.intertransfer)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
