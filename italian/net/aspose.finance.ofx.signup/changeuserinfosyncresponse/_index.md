---
title: "ChangeUserInfoSyncResponse"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Classe di risposta di sincronizzazione della modifica delle informazioni utente."
type: docs
weight: 5600
url: /it/net/aspose.finance.ofx.signup/changeuserinfosyncresponse/
---
## ChangeUserInfoSyncResponse class

Classe di risposta di sincronizzazione della modifica delle informazioni utente.

```csharp
public class ChangeUserInfoSyncResponse : AbstractSyncResponse
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [ChangeUserInfoSyncResponse](changeuserinfosyncresponse)() | Inizializza una nuova istanza della classe [`ChangeUserInfoSyncResponse`](../changeuserinfosyncresponse). |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [ChangeUserInfoTransactionResponses](../../aspose.finance.ofx.signup/changeuserinfosyncresponse/changeuserinfotransactionresponses) { get; set; } | Ottiene o imposta la raccolta di [`ChangeUserInfoTransactionResponse`](../changeuserinfotransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Sì se il token nella richiesta di sincronizzazione è più vecchio della prima voce nella tabella della cronologia del server. In questo caso, alcune risposte sono state perse. No se il token nella richiesta di sincronizzazione è più recente o corrisponde a un token nella tabella della cronologia del server. |
| [OfxExtension](../../aspose.finance.ofx.signup/changeuserinfosyncresponse/ofxextension) { get; set; } | Ottiene o imposta il [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Ottiene o imposta il nuovo token di sincronizzazione. |

### Vedi anche

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Signup](../../aspose.finance.ofx.signup)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
