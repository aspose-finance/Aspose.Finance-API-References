---
title: "ChangeUserInfoSyncResponse"
second_title: "Aspose.Finance för .NET API-referens"
description: "Klass för svar på synkronisering av ändring av användarinformation."
type: docs
weight: 5600
url: /sv/net/aspose.finance.ofx.signup/changeuserinfosyncresponse/
---
## ChangeUserInfoSyncResponse class

Klass för svar på synkronisering av ändring av användarinformation.

```csharp
public class ChangeUserInfoSyncResponse : AbstractSyncResponse
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [ChangeUserInfoSyncResponse](changeuserinfosyncresponse)() | Initierar en ny instans av [`ChangeUserInfoSyncResponse`](../changeuserinfosyncresponse) klass. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [ChangeUserInfoTransactionResponses](../../aspose.finance.ofx.signup/changeuserinfosyncresponse/changeuserinfotransactionresponses) { get; set; } | Hämtar eller anger samlingen av [`ChangeUserInfoTransactionResponse`](../changeuserinfotransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ja om token i synkroniseringsbegäran är äldre än den tidigaste posten i serverns historiktabell. I detta fall har vissa svar gått förlorade. Nej om token i synkroniseringsbegäran är nyare än eller matchar en token i serverns historiktabell. |
| [OfxExtension](../../aspose.finance.ofx.signup/changeuserinfosyncresponse/ofxextension) { get; set; } | Hämtar eller anger [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Hämtar eller anger den nya synkroniseringstoken. |

### Se även

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Signup](../../aspose.finance.ofx.signup)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
