---
title: "BillPayMessageSetV1"
second_title: "Aspose.Finance för .NET API-referens"
description: "Version 1 av fakturabetalningsmeddelandesats."
type: docs
weight: 4420
url: /sv/net/aspose.finance.ofx.profile/billpaymessagesetv1/
---
## BillPayMessageSetV1 class

Version 1 av fakturabetalningsmeddelandesats.

```csharp
public class BillPayMessageSetV1 : AbstractMessageSetVersion
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [BillPayMessageSetV1](billpaymessagesetv1)() | Initierar en ny instans av klassen [`BillPayMessageSetV1`](../billpaymessagesetv1). |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [BillPresentmentContext](../../aspose.finance.ofx.profile/billpaymessagesetv1/billpresentmentcontext) { get; set; } | Hämtar eller anger om betalningsleverantören stödjer fakturapresentationens kontextinformation i betalningsoperationer. |
| [CanAddPayee](../../aspose.finance.ofx.profile/billpaymessagesetv1/canaddpayee) { get; set; } | Hämtar eller anger om användaren kan lägga till mottagare. Om falskt, är användaren begränsad till mottagare som lagts till i användarens mottagarlista av betalningssystemet. |
| [CanModificationModels](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationmodels) { get; set; } | Hämtar eller anger huruvida ändringar av modeller tillåts. |
| [CanModificationPayments](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationpayments) { get; set; } | Hämtar eller anger huruvida ändringar av betalningar tillåts. |
| [DaysWithdrawal](../../aspose.finance.ofx.profile/billpaymessagesetv1/dayswithdrawal) { get; set; } | Hämtar eller anger förskjutningen till uttagsdatumet. |
| [DefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/defaultdaystopay) { get; set; } | Hämtar eller anger standardantalet dagar för att betala med check (förutom via överföring). |
| [DifferentFirstPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentfirstpayment) { get; set; } | Hämtar eller anger huruvida stöd för att specificera ett annat belopp för den första betalningen som genereras av en modell |
| [DifferentLastPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentlastpayment) { get; set; } | Hämtar eller anger huruvida stöd för att specificera ett annat belopp för den sista betalningen som genereras av en modell |
| [HasExtendedPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/hasextendedpayment) { get; set; } | Hämtar eller anger huruvida !:ExtendedPayment affärsbetalning stöds. |
| [MessageSetCore](../../aspose.finance.ofx.profile/abstractmessagesetversion/messagesetcore) { get; set; } | Hämtar eller anger [`MessageSetCore`](../abstractmessagesetversion/messagesetcore). |
| [ModelWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/modelwindow) { get; set; } | Hämtar eller anger modellfönstret; antalet dagar innan en återkommande transaktion är schemalagd för bearbetning som den skapas i systemet. |
| [PaymentByAddress](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbyaddress) { get; set; } | Hämtar eller anger huruvida stöd för betalningar till mottagare identifierade via faktureringsadress, det vill säga [`Payee`](../../aspose.finance.ofx/payee). |
| [PaymentByPayeeId](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbypayeeid) { get; set; } | Hämtar eller anger huruvida stöd för betalningar till mottagare identifierade med ett servertillhandahållet mottagar-ID. |
| [PaymentByTransfer](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbytransfer) { get; set; } | Hämtar eller anger huruvida betalningar till mottagare identifierade via destinationskonto |
| [PostProcessWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/postprocesswindow) { get; set; } | Hämtar eller anger antalet dagar efter att en transaktion har bearbetats som den är tillgänglig för statusförfrågningar. |
| [ProcessingDaysOffs](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingdaysoffs) { get; set; } | Hämtar eller anger veckodagarna då ingen bearbetning sker. |
| [ProcessingEndTime](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingendtime) { get; set; } | Hämtar eller anger tidpunkten på dagen då dagens bearbetning avslutas. |
| [StatusViaMods](../../aspose.finance.ofx.profile/billpaymessagesetv1/statusviamods) { get; set; } | Om true, stödjer server kommunikation av serverinitierade betalningsstatusändringar via !:PaymentModResponse-meddelandet. |
| [TransferDaysWithdraw](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdayswithdraw) { get; set; } | Hämtar eller anger antalet dagar före bearbetningsdatum då medel dras för betalning via överföring. |
| [TransferDefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdefaultdaystopay) { get; set; } | Hämtar eller anger standardantalet dagar för att betala via överföring. |

### Se även

* class [AbstractMessageSetVersion](../abstractmessagesetversion)
* namespace [Aspose.Finance.Ofx.Profile](../../aspose.finance.ofx.profile)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
