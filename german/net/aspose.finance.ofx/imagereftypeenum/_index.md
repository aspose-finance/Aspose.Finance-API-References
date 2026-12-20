---
title: "ImageRefTypeEnum"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Bildreferenz‑Typ Aufzählung."
type: docs
weight: 2320
url: /de/net/aspose.finance.ofx/imagereftypeenum/
---
## ImageRefTypeEnum enumeration

Bildreferenz‑Typ Aufzählung.

```csharp
public enum ImageRefTypeEnum
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| OPAQUE | `0` | Das Bild wird über eine explizite OFX [`ImageRequest`](../../aspose.finance.ofx.image/imagerequest)-Anfrage abgerufen, der die Bilddaten folgen. |
| URL | `1` | Das Bild wird direkt über die bereitgestellte URL abgerufen. Das Bild kann nicht über eine OFX‑Bildanfrage abgerufen werden. Es wird erwartet, dass der Client keine Authentifizierung bereitstellt und einfach der angegebenen URL folgt. |
| FORMURL | `2` | Das Bild wird direkt über eine kodierte URL abgerufen. Das Bild kann nicht über eine OFX‑Bildanfrage abgerufen werden. Es wird erwartet, dass der Client eine Authentifizierung an den Server sendet. |

### Siehe auch

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
