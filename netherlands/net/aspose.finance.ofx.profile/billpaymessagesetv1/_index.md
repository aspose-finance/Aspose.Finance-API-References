---
title: "BillPayMessageSetV1"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Versie 1 van factuurbetalingsberichtenset."
type: docs
weight: 4420
url: /nl/net/aspose.finance.ofx.profile/billpaymessagesetv1/
---
## BillPayMessageSetV1 class

Versie 1 van factuurbetalingsberichtenset.

```csharp
public class BillPayMessageSetV1 : AbstractMessageSetVersion
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [BillPayMessageSetV1](billpaymessagesetv1)() | Initialiseert een nieuw exemplaar van de klasse [`BillPayMessageSetV1`](../billpaymessagesetv1). |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [BillPresentmentContext](../../aspose.finance.ofx.profile/billpaymessagesetv1/billpresentmentcontext) { get; set; } | Haalt op of stelt in of de betalingsprovider factuurpresentatie‑contextinformatie ondersteunt in betalingsbewerkingen. |
| [CanAddPayee](../../aspose.finance.ofx.profile/billpaymessagesetv1/canaddpayee) { get; set; } | Haalt op of stelt in of de gebruiker begunstigden kan toevoegen. Indien onwaar, is de gebruiker beperkt tot begunstigden die door het betalingssysteem aan de begunstigdenlijst van de gebruiker zijn toegevoegd. |
| [CanModificationModels](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationmodels) { get; set; } | Haalt op of stelt in of wijzigingen aan modellen zijn toegestaan. |
| [CanModificationPayments](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationpayments) { get; set; } | Haalt op of stelt in of wijzigingen aan betalingen zijn toegestaan. |
| [DaysWithdrawal](../../aspose.finance.ofx.profile/billpaymessagesetv1/dayswithdrawal) { get; set; } | Haalt de offset tot de opnamedatum op of stelt deze in. |
| [DefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/defaultdaystopay) { get; set; } | Haalt het standaard aantal dagen om per cheque te betalen op of stelt dit in (behalve via overschrijving). |
| [DifferentFirstPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentfirstpayment) { get; set; } | Haalt op of stelt in of ondersteuning voor het specificeren van een ander bedrag voor de eerste betaling die door een model wordt gegenereerd. |
| [DifferentLastPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentlastpayment) { get; set; } | Haalt op of stelt in of ondersteuning voor het specificeren van een ander bedrag voor de laatste betaling die door een model wordt gegenereerd. |
| [HasExtendedPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/hasextendedpayment) { get; set; } | Haalt op of stelt in of de !:ExtendedPayment zakelijke betaling wordt ondersteund. |
| [MessageSetCore](../../aspose.finance.ofx.profile/abstractmessagesetversion/messagesetcore) { get; set; } | Geeft of stelt de [`MessageSetCore`](../abstractmessagesetversion/messagesetcore) in. |
| [ModelWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/modelwindow) { get; set; } | Haalt het modelvenster op of stelt dit in; het aantal dagen vóórdat een terugkerende transactie gepland staat om verwerkt te worden, waarna deze in het systeem wordt aangemaakt. |
| [PaymentByAddress](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbyaddress) { get; set; } | Haalt op of stelt in of betalingen aan begunstigden die via factuuradres zijn geïdentificeerd, namelijk de [`Payee`](../../aspose.finance.ofx/payee), worden ondersteund. |
| [PaymentByPayeeId](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbypayeeid) { get; set; } | Haalt op of stelt in of betalingen aan begunstigden die via een door de server geleverde begunstigde‑ID zijn geïdentificeerd, worden ondersteund. |
| [PaymentByTransfer](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbytransfer) { get; set; } | Haalt op of stelt in of betalingen aan begunstigden die via een bestemmingsrekening zijn geïdentificeerd. |
| [PostProcessWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/postprocesswindow) { get; set; } | Haalt het aantal dagen na verwerking van een transactie op of stelt dit in waarin deze toegankelijk is voor statusvragen. |
| [ProcessingDaysOffs](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingdaysoffs) { get; set; } | Haalt de dagen van de week op of stelt deze in waarop geen verwerking plaatsvindt. |
| [ProcessingEndTime](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingendtime) { get; set; } | Haalt de tijd van de dag op of stelt deze in waarop de verwerking van die dag eindigt. |
| [StatusViaMods](../../aspose.finance.ofx.profile/billpaymessagesetv1/statusviamods) { get; set; } | Indien true, ondersteunt de server communicatie van door de server geïnitieerde betalingsstatuswijzigingen via het !:PaymentModResponse‑bericht. |
| [TransferDaysWithdraw](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdayswithdraw) { get; set; } | Haalt het aantal dagen vóór de verwerkingsdatum op of stelt dit in waarin gelden worden afgeschreven voor betaling via overschrijving. |
| [TransferDefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdefaultdaystopay) { get; set; } | Haalt het standaard aantal dagen om via overschrijving te betalen op of stelt dit in. |

### Zie ook

* class [AbstractMessageSetVersion](../abstractmessagesetversion)
* namespace [Aspose.Finance.Ofx.Profile](../../aspose.finance.ofx.profile)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
