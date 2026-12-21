---
title: "WireSyncResponse"
second_title: "Aspose.Finance för .NET API-referens"
description: "Wire transaction synkroniseringssvar klass."
type: docs
weight: 6440
url: /sv/net/aspose.finance.ofx.wiretransfer/wiresyncresponse/
---
## WireSyncResponse class

Wire transaction synkroniseringssvar klass.

```csharp
public class WireSyncResponse : AbstractSyncResponse
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [WireSyncResponse](wiresyncresponse)() | Initierar en ny instans av klassen [`WireSyncResponse`](../wiresyncresponse). |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [BankAccountFrom](../../aspose.finance.ofx.wiretransfer/wiresyncresponse/bankaccountfrom) { get; set; } | Hämtar eller anger avsändaren för [`BankAccount`](../../aspose.finance.ofx/bankaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja om token i synkroniseringsbegäran är äldre än den tidigaste posten i serverns historiktabell. I detta fall har vissa svar gått förlorade. Nej om token i synkroniseringsbegäran är nyare än eller matchar en token i serverns historiktabell. |
| [OfxExtension](../../aspose.finance.ofx.wiretransfer/wiresyncresponse/ofxextension) { get; set; } | Hämtar eller anger [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Hämtar eller anger den nya synkroniseringstoken. |
| [WireTransactionResponses](../../aspose.finance.ofx.wiretransfer/wiresyncresponse/wiretransactionresponses) { get; set; } | Hämtar eller anger samlingen av [`WireTransactionResponse`](../wiretransactionresponse). |

### Se även

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.WireTransfer](../../aspose.finance.ofx.wiretransfer)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
