---
title: "PaymentSyncResponse"
second_title: "Aspose.Finance för .NET API-referens"
description: "Betalningssynkroniseringssvars-klass."
type: docs
weight: 1250
url: /sv/net/aspose.finance.ofx.billpay/paymentsyncresponse/
---
## PaymentSyncResponse class

Betalningssynkroniseringssvars-klass.

```csharp
public class PaymentSyncResponse : AbstractSyncResponse
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [PaymentSyncResponse](paymentsyncresponse)() | Initierar en ny instans av [`PaymentSyncResponse`](../paymentsyncresponse) klass. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [BankAccountFrom](../../aspose.finance.ofx.billpay/paymentsyncresponse/bankaccountfrom) { get; set; } | Hämtar eller anger avsändaren för [`BankAccount`](../../aspose.finance.ofx/bankaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja om token i synkroniseringsbegäran är äldre än den tidigaste posten i serverns historiktabell. I detta fall har vissa svar gått förlorade. Nej om token i synkroniseringsbegäran är nyare än eller matchar en token i serverns historiktabell. |
| [OfxExtension](../../aspose.finance.ofx.billpay/paymentsyncresponse/ofxextension) { get; set; } | Hämtar eller anger [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [PaymentTransactionResponses](../../aspose.finance.ofx.billpay/paymentsyncresponse/paymenttransactionresponses) { get; set; } | Hämtar eller anger samlingen av [`PaymentTransactionResponse`](../paymenttransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Hämtar eller anger den nya synkroniseringstoken. |

### Se även

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
