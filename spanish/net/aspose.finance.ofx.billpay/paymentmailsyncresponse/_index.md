---
title: "PaymentMailSyncResponse"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Clase de respuesta de sincronización de correo de pago."
type: docs
weight: 1150
url: /es/net/aspose.finance.ofx.billpay/paymentmailsyncresponse/
---
## PaymentMailSyncResponse class

Clase de respuesta de sincronización de correo de pago.

```csharp
public class PaymentMailSyncResponse : AbstractSyncResponse
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [PaymentMailSyncResponse](paymentmailsyncresponse)() | Inicializa una nueva instancia de la clase [`PaymentMailSyncResponse`](../paymentmailsyncresponse). |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Sí si el token en la solicitud de sincronización es más antiguo que la primera entrada en la tabla de historial del servidor. En este caso, se han perdido algunas respuestas. No si el token en la solicitud de sincronización es más reciente o coincide con un token en la tabla de historial del servidor. |
| [OfxExtension](../../aspose.finance.ofx.billpay/paymentmailsyncresponse/ofxextension) { get; set; } | Obtiene o establece el [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [PaymentMailTransactionResponses](../../aspose.finance.ofx.billpay/paymentmailsyncresponse/paymentmailtransactionresponses) { get; set; } | Obtiene o establece la colección de [`PaymentMailTransactionResponse`](../paymentmailtransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Obtiene o establece el nuevo token de sincronización. |

### Ver también

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
