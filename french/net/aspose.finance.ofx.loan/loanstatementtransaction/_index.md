---
title: "LoanStatementTransaction"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Cette classe décrit une transaction unique. Elle identifie le type de la transaction et la date à laquelle elle a été enregistrée. La classe peut également fournir des informations supplémentaires pour aider le client à reconnaître la transaction, le numéro de chèque, le nom, le mémo et les images."
type: docs
weight: 3980
url: /fr/net/aspose.finance.ofx.loan/loanstatementtransaction/
---
## LoanStatementTransaction class

Cette classe décrit une transaction unique. Elle identifie le type de la transaction et la date à laquelle elle a été affichée. La classe peut également fournir des informations supplémentaires pour aider le client à reconnaître la transaction : numéro de chèque, nom, mémo et images.

```csharp
public class LoanStatementTransaction
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [LoanStatementTransaction](loanstatementtransaction)() | Initialise une nouvelle instance de la classe [`LoanStatementTransaction`](../loanstatementtransaction). |

## Propriétés

| Nom | Description |
| --- | --- |
| [AccountTo](../../aspose.finance.ofx.loan/loanstatementtransaction/accountto) { get; set; } | Obtient ou définit le compte destinataire, [`BankAccount`](../../aspose.finance.ofx/bankaccount) ou [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [CheckNumber](../../aspose.finance.ofx.loan/loanstatementtransaction/checknumber) { get; set; } | Obtient ou définit le numéro de chèque. |
| [CorrectFITransactionId](../../aspose.finance.ofx.loan/loanstatementtransaction/correctfitransactionid) { get; set; } | Obtient ou définit l’ID de transaction corrigée. Si présent, le FITransactionId d’une transaction précédemment envoyée qui est corrigée par cet enregistrement. |
| [CorrectiveAction](../../aspose.finance.ofx.loan/loanstatementtransaction/correctiveaction) { get; set; } | Obtient ou définit l’action corrective. |
| [Currency](../../aspose.finance.ofx.loan/loanstatementtransaction/currency) { get; set; } | Obtient ou définit la [`Currency`](./currency). |
| [ExtendedName](../../aspose.finance.ofx.loan/loanstatementtransaction/extendedname) { get; set; } | Obtient ou définit le nom étendu du bénéficiaire ou la description de la transaction. |
| [FITransactionId](../../aspose.finance.ofx.loan/loanstatementtransaction/fitransactionid) { get; set; } | Obtient ou définit l’ID de transaction émis par l’institution financière. |
| [ImageDatas](../../aspose.finance.ofx.loan/loanstatementtransaction/imagedatas) { get; set; } | Obtient ou définit la collection de [`ImageData`](../../aspose.finance.ofx/imagedata). |
| [LoanTransactionAmount](../../aspose.finance.ofx.loan/loanstatementtransaction/loantransactionamount) { get; set; } | Obtient ou définit le [`LoanTransactionAmount`](./loantransactionamount). |
| [LoanTransactionType](../../aspose.finance.ofx.loan/loanstatementtransaction/loantransactiontype) { get; set; } | Obtient ou définit le type de transaction de prêt. |
| [Memo](../../aspose.finance.ofx.loan/loanstatementtransaction/memo) { get; set; } | Obtient ou définit les informations supplémentaires. |
| [Name](../../aspose.finance.ofx.loan/loanstatementtransaction/name) { get; set; } | Obtient ou définit le nom du bénéficiaire ou la description de la transaction. |
| [OriginCurrency](../../aspose.finance.ofx.loan/loanstatementtransaction/origincurrency) { get; set; } | Obtient ou définit l'origine [`Currency`](./currency). |
| [PostedDate](../../aspose.finance.ofx.loan/loanstatementtransaction/posteddate) { get; set; } | Obtient ou définit la date à laquelle la transaction a été enregistrée sur le compte. |
| [ReferenceNumber](../../aspose.finance.ofx.loan/loanstatementtransaction/referencenumber) { get; set; } | Obtient ou définit le numéro de référence qui identifie de manière unique la transaction. |
| [ServerTransactionId](../../aspose.finance.ofx.loan/loanstatementtransaction/servertransactionid) { get; set; } | Obtient ou définit l'ID de transaction attribué par le serveur. |
| [TransactionAmount](../../aspose.finance.ofx.loan/loanstatementtransaction/transactionamount) { get; set; } | Obtient ou définit le montant de la transaction. |
| [UserDate](../../aspose.finance.ofx.loan/loanstatementtransaction/userdate) { get; set; } | Obtient ou définit la date à laquelle l'utilisateur a initié la transaction, si connue. |

### Voir aussi

* namespace [Aspose.Finance.Ofx.Loan](../../aspose.finance.ofx.loan)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
