---
title: "LoanMailSyncResponse"
second_title: "Aspose.Finance för .NET API-referens"
description: "Låne-e-postsynkroniseringssvar klass."
type: docs
weight: 3890
url: /sv/net/aspose.finance.ofx.loan/loanmailsyncresponse/
---
## LoanMailSyncResponse class

Låne-e-postsynkroniseringssvar klass.

```csharp
public class LoanMailSyncResponse : AbstractSyncResponse
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [LoanMailSyncResponse](loanmailsyncresponse)() | Initierar en ny instans av [`LoanMailSyncResponse`](../loanmailsyncresponse) klass. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [LoanAccountFrom](../../aspose.finance.ofx.loan/loanmailsyncresponse/loanaccountfrom) { get; set; } | Hämtar eller anger avsändaren för [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [LoanMailTransactionResponses](../../aspose.finance.ofx.loan/loanmailsyncresponse/loanmailtransactionresponses) { get; set; } | Hämtar eller anger samlingen av [`LoanMailTransactionResponse`](../loanmailtransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja om token i synkroniseringsbegäran är äldre än den tidigaste posten i serverns historiktabell. I detta fall har vissa svar gått förlorade. Nej om token i synkroniseringsbegäran är nyare än eller matchar en token i serverns historiktabell. |
| [OfxExtension](../../aspose.finance.ofx.loan/loanmailsyncresponse/ofxextension) { get; set; } | Hämtar eller anger [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Hämtar eller anger den nya synkroniseringstoken. |

### Se även

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Loan](../../aspose.finance.ofx.loan)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
