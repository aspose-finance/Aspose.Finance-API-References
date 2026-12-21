---
title: "PayeeSyncResponse"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Clase de respuesta de sincronización de lista de beneficiarios."
type: docs
weight: 1020
url: /es/net/aspose.finance.ofx.billpay/payeesyncresponse/
---
## PayeeSyncResponse class

Clase de respuesta de sincronización de lista de beneficiarios.

```csharp
public class PayeeSyncResponse : AbstractSyncResponse
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [PayeeSyncResponse](payeesyncresponse)() | Inicializa una nueva instancia de la clase [`PayeeSyncResponse`](../payeesyncresponse). |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Sí si el token en la solicitud de sincronización es más antiguo que la primera entrada en la tabla de historial del servidor. En este caso, se han perdido algunas respuestas. No si el token en la solicitud de sincronización es más reciente o coincide con un token en la tabla de historial del servidor. |
| [OfxExtension](../../aspose.finance.ofx.billpay/payeesyncresponse/ofxextension) { get; set; } | Obtiene o establece el [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [PayeeTransactionResponses](../../aspose.finance.ofx.billpay/payeesyncresponse/payeetransactionresponses) { get; set; } | Obtiene o establece la colección de [`PayeeTransactionResponse`](../payeetransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Obtiene o establece el nuevo token de sincronización. |

### Ver también

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
