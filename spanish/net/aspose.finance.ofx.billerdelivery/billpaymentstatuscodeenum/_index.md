---
title: "BillPaymentStatusCodeEnum"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Enumeración de códigos de estado de pago de factura."
type: docs
weight: 1440
url: /es/net/aspose.finance.ofx.billerdelivery/billpaymentstatuscodeenum/
---
## BillPaymentStatusCodeEnum enumeration

Enumeración de códigos de estado de pago de factura.

```csharp
public enum BillPaymentStatusCodeEnum
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| PAIDOUTOFBAND | `0` | Se ha iniciado un pago para esta factura mediante un mecanismo que no informa el estado a través de OFX. Este estado está destinado a indicar que el cliente ha pagado al facturador directamente con efectivo o un cheque, o ha iniciado un pago electrónico mediante un mecanismo que no informa el estado del pago a través de OFX. |
| AUTOPAY | `1` | El facturador o proveedor de servicios iniciará el pago basándose en una preautorización del cliente, típicamente una instrucción “válida hasta cancelación” sin fecha de finalización definida. En EE. UU. esto a menudo se implementa mediante un débito ACH preautorizado recurrente, aunque algunos facturadores ofrecen pago automático preautorizado mediante tarjeta de crédito. Los ejemplos incluyen deducciones mensuales para cubrir una hipoteca, pagos regulares de una cuenta corriente a una tarjeta de crédito, y el Servicio de Pago Automático (APS) ofrecido por muchas compañías de servicios públicos. Al igual que NONE, este puede ser el estado de pago inicial de la factura. |
| CANCELLED | `2` | El cliente canceló el pago que había sido programado previamente. |
| UNPAYABLE | `3` | Ninguno de los instrumentos de pago permitidos para esta factura es compatible con el Proveedor de Pago. Esto está destinado a usarse cuando la factura restringe el pago a un subconjunto de los instrumentos de pago permitidos en la entrada del Directorio del Facturador. Esto podría ocurrir si el Proveedor de Pago o el Facturador cambiaron sus tipos de instrumentos de pago compatibles después de la inscripción y activación de la cuenta. |
| NONE | `4` | No hay ningún pago programado, ni se ha realizado uno contra esta factura. Este puede ser el estado de pago inicial de una factura. |
| SCHEDULED | `5` | Se ha programado un pago, pero aún no se ha procesado contra esta factura. |
| PROCESSED | `6` | El pago ha sido procesado contra esta factura y ya no puede cancelarse. |
| POSTED | `7` | El facturador ha registrado el pago contra esta factura. |

### Ver también

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
