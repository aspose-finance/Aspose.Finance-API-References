---
title: "ImageRefTypeEnum"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Énumération du type de référence d'image."
type: docs
weight: 2320
url: /fr/net/aspose.finance.ofx/imagereftypeenum/
---
## ImageRefTypeEnum enumeration

Énumération du type de référence d'image.

```csharp
public enum ImageRefTypeEnum
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| OPAQUE | `0` | L'image est accessible via une requête OFX explicite [`ImageRequest`](../../aspose.finance.ofx.image/imagerequest), qui sera suivie des données de l'image. |
| URL | `1` | L'image est accessible directement via l'URL fournie. L'image ne peut pas être récupérée via une requête d'image OFX. L'attente est que le client ne fournisse pas d'authentification et suive simplement l'URL fournie. |
| FORMURL | `2` | L'image est accessible directement via une URL encodée. L'image ne peut pas être récupérée via une requête d'image OFX. L'attente est que le client envoie une authentification au serveur. |

### Voir aussi

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
