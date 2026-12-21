---
title: "ImageRefTypeEnum"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Enum del tipo di riferimento immagine."
type: docs
weight: 2320
url: /it/net/aspose.finance.ofx/imagereftypeenum/
---
## ImageRefTypeEnum enumeration

Enum del tipo di riferimento immagine.

```csharp
public enum ImageRefTypeEnum
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| OPAQUE | `0` | L'immagine è accessibile tramite una richiesta OFX esplicita di [`ImageRequest`](../../aspose.finance.ofx.image/imagerequest), che sarà seguita dai dati dell'immagine. |
| URL | `1` | L'immagine è accessibile direttamente tramite l'URL fornito. L'immagine non può essere recuperata tramite una richiesta immagine OFX. Ci si aspetta che il client non fornisca autenticazione e segua semplicemente l'URL fornito. |
| FORMURL | `2` | L'immagine è accessibile direttamente tramite un URL codificato. L'immagine non può essere recuperata tramite una richiesta immagine OFX. Ci si aspetta che il client invii l'autenticazione al server. |

### Vedi anche

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
