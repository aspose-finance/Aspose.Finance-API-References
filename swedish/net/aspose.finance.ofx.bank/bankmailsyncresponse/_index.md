---
title: "BankMailSyncResponse"
second_title: "Aspose.Finance för .NET API-referens"
description: "Bank e-postsynkroniseringssvarsklass."
type: docs
weight: 340
url: /sv/net/aspose.finance.ofx.bank/bankmailsyncresponse/
---
## BankMailSyncResponse class

Bank e-postsynkroniseringssvarsklass.

```csharp
public class BankMailSyncResponse : AbstractSyncResponse
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [BankMailSyncResponse](bankmailsyncresponse)() | Initierar en ny instans av [`BankMailSyncResponse`](../bankmailsyncresponse) klass. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/bankmailsyncresponse/accountfrom) { get; set; } | Hämtar eller anger från för [`BankAccount`](../../aspose.finance.ofx/bankaccount) eller [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount). |
| [BankMailTransactionResponses](../../aspose.finance.ofx.bank/bankmailsyncresponse/bankmailtransactionresponses) { get; set; } | Hämtar eller anger samlingen av [`BankMailTransactionResponse`](../bankmailtransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja om token i synkroniseringsbegäran är äldre än den tidigaste posten i serverns historiktabell. I detta fall har vissa svar gått förlorade. Nej om token i synkroniseringsbegäran är nyare än eller matchar en token i serverns historiktabell. |
| [OfxExtension](../../aspose.finance.ofx.bank/bankmailsyncresponse/ofxextension) { get; set; } | Hämtar eller anger [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Hämtar eller anger den nya synkroniseringstoken. |

### Se även

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
