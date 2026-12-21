---
title: "BillStatusCodeEnum"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Enumeración de códigos de estado de factura."
type: docs
weight: 1470
url: /es/net/aspose.finance.ofx.billerdelivery/billstatuscodeenum/
---
## BillStatusCodeEnum enumeration

Enumeración de códigos de estado de factura.

```csharp
public enum BillStatusCodeEnum
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| WITHDRAWN | `0` | El emisor o publicador ya no desea que esta factura se muestre. |
| UNDELIVERABLE | `1` | Los intentos de entregar esta factura al consumidor de manera oportuna han fallado. Este estado generalmente no se usa al presentar una factura a un consumidor. Sin embargo, las notificaciones que utilizan este estado cubren muchos casos útiles. |
| NEW | `2` | El servidor no ha enviado la factura ni al cliente ni al proxy del cliente. Este es el código de estado inicial de una factura. |
| DELIVERED | `3` | El servidor ha enviado la factura a un cliente o al proxy del cliente. |
| VIEWED | `4` | El cliente ha visto la factura. Implica el estado previo de ENTREGADO. |
| RETIRED | `5` | El cliente ya no desea ver esta factura. Implica el estado previo de ENTREGADO. |

### Ver también

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
