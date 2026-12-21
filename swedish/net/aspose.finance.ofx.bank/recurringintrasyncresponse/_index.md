---
title: "RecurringIntraSyncResponse"
second_title: "Aspose.Finance för .NET API-referens"
description: "Återkommande internbanktransaktionssynkroniseringsrespons klass."
type: docs
weight: 600
url: /sv/net/aspose.finance.ofx.bank/recurringintrasyncresponse/
---
## RecurringIntraSyncResponse class

Återkommande internbanktransaktionssynkroniseringsrespons klass.

```csharp
public class RecurringIntraSyncResponse : AbstractSyncResponse
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [RecurringIntraSyncResponse](recurringintrasyncresponse)() | Initierar en ny instans av [`RecurringIntraSyncResponse`](../recurringintrasyncresponse)-klassen. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/recurringintrasyncresponse/accountfrom) { get; set; } | Hämtar eller anger avsändaren för [`BankAccount`](../../aspose.finance.ofx/bankaccount) eller [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) eller [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja om token i synkroniseringsbegäran är äldre än den tidigaste posten i serverns historiktabell. I detta fall har vissa svar gått förlorade. Nej om token i synkroniseringsbegäran är nyare än eller matchar en token i serverns historiktabell. |
| [OfxExtension](../../aspose.finance.ofx.bank/recurringintrasyncresponse/ofxextension) { get; set; } | Hämtar eller anger [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [RecurringIntraTransactionResponses](../../aspose.finance.ofx.bank/recurringintrasyncresponse/recurringintratransactionresponses) { get; set; } | Hämtar eller anger samlingen av [`RecurringIntraTransactionResponse`](../recurringintratransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Hämtar eller anger den nya synkroniseringstoken. |

### Se även

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
