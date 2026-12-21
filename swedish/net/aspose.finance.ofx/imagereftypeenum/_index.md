---
title: "ImageRefTypeEnum"
second_title: "Aspose.Finance för .NET API-referens"
description: "Bildreferenstyp enum."
type: docs
weight: 2320
url: /sv/net/aspose.finance.ofx/imagereftypeenum/
---
## ImageRefTypeEnum enumeration

Bildreferenstyp enum.

```csharp
public enum ImageRefTypeEnum
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| OPAQUE | `0` | Bilden nås via en explicit OFX [`ImageRequest`](../../aspose.finance.ofx.image/imagerequest) begäran, som följs av bilddata. |
| URL | `1` | Bilden nås direkt via den angivna URL:en. Bilden kan inte hämtas via en OFX‑bildbegäran. Förväntningen är att klienten inte kommer att tillhandahålla autentisering och helt enkelt följa den angivna URL:en. |
| FORMURL | `2` | Bilden nås direkt via en kodad URL. Bilden kan inte hämtas via en OFX‑bildbegäran. Förväntningen är att klienten kommer att skicka autentisering till servern. |

### Se även

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
