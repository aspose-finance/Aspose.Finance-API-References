---
title: "AccountSyncResponse"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Clase de respuesta de sincronización de activación de servicio."
type: docs
weight: 5540
url: /es/net/aspose.finance.ofx.signup/accountsyncresponse/
---
## AccountSyncResponse class

Clase de respuesta de sincronización de activación de servicio.

```csharp
public class AccountSyncResponse : AbstractSyncResponse
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [AccountSyncResponse](accountsyncresponse)() | Inicializa una nueva instancia de la clase [`AccountSyncResponse`](../accountsyncresponse). |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [AccountTransactionResponses](../../aspose.finance.ofx.signup/accountsyncresponse/accounttransactionresponses) { get; set; } | Obtiene o establece la colección de [`AccountTransactionResponse`](../accounttransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Sí si el token en la solicitud de sincronización es más antiguo que la primera entrada en la tabla de historial del servidor. En este caso, se han perdido algunas respuestas. No si el token en la solicitud de sincronización es más reciente o coincide con un token en la tabla de historial del servidor. |
| [OfxExtension](../../aspose.finance.ofx.signup/accountsyncresponse/ofxextension) { get; set; } | Obtiene o establece el [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Obtiene o establece el nuevo token de sincronización. |

### Ver también

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Signup](../../aspose.finance.ofx.signup)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
