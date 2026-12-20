---
title: "BillPayMessageSetV1"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Version 1 du jeu de messages de paiement de factures."
type: docs
weight: 4420
url: /fr/net/aspose.finance.ofx.profile/billpaymessagesetv1/
---
## BillPayMessageSetV1 class

Version 1 du jeu de messages de paiement de factures.

```csharp
public class BillPayMessageSetV1 : AbstractMessageSetVersion
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [BillPayMessageSetV1](billpaymessagesetv1)() | Initialise une nouvelle instance de la classe [`BillPayMessageSetV1`](../billpaymessagesetv1). |

## Propriétés

| Nom | Description |
| --- | --- |
| [BillPresentmentContext](../../aspose.finance.ofx.profile/billpaymessagesetv1/billpresentmentcontext) { get; set; } | Obtient ou définit si le fournisseur de paiement prend en charge les informations de contexte de présentation de facture dans les opérations de paiement. |
| [CanAddPayee](../../aspose.finance.ofx.profile/billpaymessagesetv1/canaddpayee) { get; set; } | Obtient ou définit si l'utilisateur peut ajouter des bénéficiaires. Si false, l'utilisateur est limité aux bénéficiaires ajoutés à la liste de bénéficiaires de l'utilisateur par le système de paiement. |
| [CanModificationModels](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationmodels) { get; set; } | Obtient ou définit si les modifications des modèles sont autorisées. |
| [CanModificationPayments](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationpayments) { get; set; } | Obtient ou définit si les modifications des paiements sont autorisées. |
| [DaysWithdrawal](../../aspose.finance.ofx.profile/billpaymessagesetv1/dayswithdrawal) { get; set; } | Obtient ou définit le décalage par rapport à la date de retrait. |
| [DefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/defaultdaystopay) { get; set; } | Obtient ou définit le nombre de jours par défaut pour payer par chèque (sauf par virement). |
| [DifferentFirstPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentfirstpayment) { get; set; } | Obtient ou définit si le support de la spécification d'un montant différent pour le premier paiement généré par un modèle |
| [DifferentLastPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentlastpayment) { get; set; } | Obtient ou définit si le support de la spécification d'un montant différent pour le dernier paiement généré par un modèle |
| [HasExtendedPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/hasextendedpayment) { get; set; } | Obtient ou définit si le support du paiement professionnel !:ExtendedPayment. |
| [MessageSetCore](../../aspose.finance.ofx.profile/abstractmessagesetversion/messagesetcore) { get; set; } | Obtient ou définit le [`MessageSetCore`](../abstractmessagesetversion/messagesetcore). |
| [ModelWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/modelwindow) { get; set; } | Obtient ou définit la fenêtre du modèle ; le nombre de jours avant qu'une transaction récurrente soit planifiée pour être traitée, où elle est instanciée dans le système. |
| [PaymentByAddress](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbyaddress) { get; set; } | Obtient ou définit si le support des paiements aux bénéficiaires identifiés par l'adresse de facturation, c’est‑à‑dire le [`Payee`](../../aspose.finance.ofx/payee). |
| [PaymentByPayeeId](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbypayeeid) { get; set; } | Obtient ou définit si le support des paiements aux bénéficiaires identifiés par un ID de bénéficiaire fourni par le serveur. |
| [PaymentByTransfer](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbytransfer) { get; set; } | Obtient ou définit si les paiements aux bénéficiaires identifiés par le compte de destination |
| [PostProcessWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/postprocesswindow) { get; set; } | Obtient ou définit le nombre de jours après le traitement d'une transaction pendant lesquels elle est accessible pour les demandes de statut. |
| [ProcessingDaysOffs](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingdaysoffs) { get; set; } | Obtient ou définit les jours de la semaine où aucun traitement n'a lieu. |
| [ProcessingEndTime](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingendtime) { get; set; } | Obtient ou définit l'heure de la journée à laquelle le traitement du jour se termine. |
| [StatusViaMods](../../aspose.finance.ofx.profile/billpaymessagesetv1/statusviamods) { get; set; } | Si vrai, le serveur prend en charge la communication des changements d'état de paiement initiés par le serveur au moyen du message !:PaymentModResponse. |
| [TransferDaysWithdraw](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdayswithdraw) { get; set; } | Obtient ou définit le nombre de jours avant la date de traitement où les fonds sont retirés pour le paiement par virement. |
| [TransferDefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdefaultdaystopay) { get; set; } | Obtient ou définit le nombre de jours par défaut pour payer par virement. |

### Voir aussi

* class [AbstractMessageSetVersion](../abstractmessagesetversion)
* namespace [Aspose.Finance.Ofx.Profile](../../aspose.finance.ofx.profile)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
