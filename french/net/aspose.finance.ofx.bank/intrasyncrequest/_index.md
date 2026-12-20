---
title: "IntraSyncRequest"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Classe de requête de synchronisation de transaction intrabancaire."
type: docs
weight: 490
url: /fr/net/aspose.finance.ofx.bank/intrasyncrequest/
---
## IntraSyncRequest class

Classe de requête de synchronisation de transaction intrabancaire.

```csharp
public class IntraSyncRequest : AbstractSyncRequest
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [IntraSyncRequest](intrasyncrequest)() | Initialise une nouvelle instance de la classe [`IntraSyncRequest`](../intrasyncrequest). |

## Propriétés

| Nom | Description |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/intrasyncrequest/accountfrom) { get; set; } | Obtient ou définit le type de [`BankAccount`](../../aspose.finance.ofx/bankaccount) ou de [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) ou de [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [IntraTransactionRequests](../../aspose.finance.ofx.bank/intrasyncrequest/intratransactionrequests) { get; set; } | Obtient ou définit la collection de [`IntraTransactionRequest`](../intratransactionrequest). |
| [OfxExtension](../../aspose.finance.ofx.bank/intrasyncrequest/ofxextension) { get; set; } | Obtient ou définit le [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Refresh](../../aspose.finance.ofx/abstractsyncrequest/refresh) { get; set; } | Obtient ou définit si la requête de rafraîchissement de l'état actuel est demandée. |
| [RejectIfMisssing](../../aspose.finance.ofx/abstractsyncrequest/rejectifmisssing) { get; set; } | Si oui, ne pas traiter les requêtes si le jeton client est périmé. |
| [Token](../../aspose.finance.ofx/abstractsyncrequest/token) { get; set; } | Obtient ou définit le jeton. |
| [TokenOnly](../../aspose.finance.ofx/abstractsyncrequest/tokenonly) { get; set; } | Obtient ou définit si la requête ne concerne que le jeton actuel sans l'historique. |

### Voir aussi

* class [AbstractSyncRequest](../../aspose.finance.ofx/abstractsyncrequest)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
