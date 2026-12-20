---
title: "PendingTransaction"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Cette classe décrit une transaction en attente unique. Elle identifie le type de la transaction et la date à laquelle elle a été initiée. La classe peut également fournir des informations supplémentaires pour aider le client à reconnaître la transaction, le numéro de chèque, le nom du bénéficiaire et la note."
type: docs
weight: 4270
url: /fr/net/aspose.finance.ofx/pendingtransaction/
---
## PendingTransaction class

Cette classe décrit une transaction en attente unique. Elle identifie le type de la transaction et la date à laquelle elle a été initiée. La classe peut également fournir des informations supplémentaires pour aider le client à reconnaître la transaction : numéro de chèque, nom du bénéficiaire et mémo.

```csharp
public class PendingTransaction
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [PendingTransaction](pendingtransaction)() | Initialise une nouvelle instance de la classe [`PendingTransaction`](../pendingtransaction). |

## Propriétés

| Nom | Description |
| --- | --- |
| [Currency](../../aspose.finance.ofx/pendingtransaction/currency) { get; set; } | Obtient ou définit la [`Currency`](./currency). |
| [ExpireDate](../../aspose.finance.ofx/pendingtransaction/expiredate) { get; set; } | Obtient ou définit la date d'expiration de la suspension de cette transaction. Valide uniquement lorsque TransactionType est HOLD. |
| [ExtendedName](../../aspose.finance.ofx/pendingtransaction/extendedname) { get; set; } | Obtient ou définit le nom étendu du bénéficiaire ou la description de la transaction. |
| [ImageDatas](../../aspose.finance.ofx/pendingtransaction/imagedatas) { get; set; } | Obtient ou définit la collection de [`ImageData`](../imagedata). |
| [Memo](../../aspose.finance.ofx/pendingtransaction/memo) { get; set; } | Obtient ou définit les informations supplémentaires |
| [Name](../../aspose.finance.ofx/pendingtransaction/name) { get; set; } | Obtient ou définit le nom du bénéficiaire ou la description de la transaction. |
| [OriginCurrency](../../aspose.finance.ofx/pendingtransaction/origincurrency) { get; set; } | Obtient ou définit l'origine [`Currency`](./currency). |
| [ReferenceNumber](../../aspose.finance.ofx/pendingtransaction/referencenumber) { get; set; } | Obtient ou définit le numéro de référence, le cas échéant, de la transaction. |
| [TransactionAmount](../../aspose.finance.ofx/pendingtransaction/transactionamount) { get; set; } | Obtient ou définit le montant de la transaction. |
| [TransactionDate](../../aspose.finance.ofx/pendingtransaction/transactiondate) { get; set; } | Obtient ou définit la date à laquelle la transaction a été initiée. |
| [TransactionType](../../aspose.finance.ofx/pendingtransaction/transactiontype) { get; set; } | Obtient ou définit le type de transaction. |

### Voir aussi

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
