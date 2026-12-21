---
title: "InvestmentMailSyncResponse"
second_title: "Aspose.Finance för .NET API-referens"
description: "Investment email Synchronization response klass."
type: docs
weight: 3010
url: /sv/net/aspose.finance.ofx.investment/investmentmailsyncresponse/
---
## InvestmentMailSyncResponse class

Investment email Synchronization response klass.

```csharp
public class InvestmentMailSyncResponse : AbstractSyncResponse
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [InvestmentMailSyncResponse](investmentmailsyncresponse)() | Initierar en ny instans av klassen [`InvestmentMailSyncResponse`](../investmentmailsyncresponse). |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [InvestmentAccountFrom](../../aspose.finance.ofx.investment/investmentmailsyncresponse/investmentaccountfrom) { get; set; } | Hämtar eller anger från-fältet för [`InvestmentAccount`](../../aspose.finance.ofx/investmentaccount). |
| [InvestmentMailTransactionResponses](../../aspose.finance.ofx.investment/investmentmailsyncresponse/investmentmailtransactionresponses) { get; set; } | Hämtar eller anger samlingen av [`InvestmentMailTransactionResponse`](../investmentmailtransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja om token i synkroniseringsbegäran är äldre än den tidigaste posten i serverns historiktabell. I detta fall har vissa svar gått förlorade. Nej om token i synkroniseringsbegäran är nyare än eller matchar en token i serverns historiktabell. |
| [OfxExtension](../../aspose.finance.ofx.investment/investmentmailsyncresponse/ofxextension) { get; set; } | Hämtar eller anger [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Hämtar eller anger den nya synkroniseringstoken. |

### Se även

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Investment](../../aspose.finance.ofx.investment)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
