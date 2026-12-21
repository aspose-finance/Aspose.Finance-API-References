---
title: "ImageRefTypeEnum"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Enumeración de tipo de referencia de imagen."
type: docs
weight: 2320
url: /es/net/aspose.finance.ofx/imagereftypeenum/
---
## ImageRefTypeEnum enumeration

Enumeración de tipo de referencia de imagen.

```csharp
public enum ImageRefTypeEnum
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| OPAQUE | `0` | La imagen se accede mediante una solicitud explícita de OFX [`ImageRequest`](../../aspose.finance.ofx.image/imagerequest), que será seguida por los datos de la imagen. |
| URL | `1` | La imagen se accede directamente mediante la URL proporcionada. No se puede recuperar la imagen mediante una solicitud de imagen OFX. Se espera que el cliente no proporcione autenticación y simplemente siga la URL proporcionada. |
| FORMURL | `2` | La imagen se accede directamente mediante una URL codificada. No se puede recuperar la imagen mediante una solicitud de imagen OFX. Se espera que el cliente envíe autenticación al servidor. |

### Ver también

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
