---
title: "AbstractSyncResponse"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Clase base abstracta de clases relacionadas con respuestas de sincronización"
type: docs
weight: 110
url: /es/net/aspose.finance.ofx/abstractsyncresponse/
---
## AbstractSyncResponse class

Clase base abstracta de clases relacionadas con respuestas de sincronización

```csharp
public class AbstractSyncResponse : AbstractResponse
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Sí si el token en la solicitud de sincronización es más antiguo que la primera entrada en la tabla de historial del servidor. En este caso, se han perdido algunas respuestas. No si el token en la solicitud de sincronización es más reciente o coincide con un token en la tabla de historial del servidor. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Obtiene o establece el nuevo token de sincronización. |

### Ver también

* class [AbstractResponse](../abstractresponse)
* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
