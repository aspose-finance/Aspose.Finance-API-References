---
title: "BillPayMessageSetV1"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Versión 1 del conjunto de mensajes de pago de facturas."
type: docs
weight: 4420
url: /es/net/aspose.finance.ofx.profile/billpaymessagesetv1/
---
## BillPayMessageSetV1 class

Versión 1 del conjunto de mensajes de pago de facturas.

```csharp
public class BillPayMessageSetV1 : AbstractMessageSetVersion
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [BillPayMessageSetV1](billpaymessagesetv1)() | Inicializa una nueva instancia de la clase [`BillPayMessageSetV1`](../billpaymessagesetv1). |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [BillPresentmentContext](../../aspose.finance.ofx.profile/billpaymessagesetv1/billpresentmentcontext) { get; set; } | Obtiene o establece si el proveedor de pagos admite información de contexto de presentación de facturas en las operaciones de pago. |
| [CanAddPayee](../../aspose.finance.ofx.profile/billpaymessagesetv1/canaddpayee) { get; set; } | Obtiene o establece si el usuario puede agregar beneficiarios. Si es falso, el usuario está restringido a los beneficiarios añadidos a la lista de beneficiarios del usuario por el sistema de pagos. |
| [CanModificationModels](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationmodels) { get; set; } | Obtiene o establece si permite modificaciones a los modelos. |
| [CanModificationPayments](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationpayments) { get; set; } | Obtiene o establece si permite modificaciones a los pagos. |
| [DaysWithdrawal](../../aspose.finance.ofx.profile/billpaymessagesetv1/dayswithdrawal) { get; set; } | Obtiene o establece el desplazamiento a la fecha de retiro. |
| [DefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/defaultdaystopay) { get; set; } | Obtiene o establece el número predeterminado de días para pagar con cheque (excepto por transferencia). |
| [DifferentFirstPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentfirstpayment) { get; set; } | Obtiene o establece si se admite especificar una cantidad diferente para el primer pago generado por un modelo |
| [DifferentLastPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentlastpayment) { get; set; } | Obtiene o establece si se admite especificar una cantidad diferente para el último pago generado por un modelo |
| [HasExtendedPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/hasextendedpayment) { get; set; } | Obtiene o establece si admite el pago comercial !:ExtendedPayment. |
| [MessageSetCore](../../aspose.finance.ofx.profile/abstractmessagesetversion/messagesetcore) { get; set; } | Obtiene o establece el [`MessageSetCore`](../abstractmessagesetversion/messagesetcore). |
| [ModelWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/modelwindow) { get; set; } | Obtiene o establece la ventana del modelo; el número de días antes de que una transacción recurrente programada para ser procesada se instancie en el sistema. |
| [PaymentByAddress](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbyaddress) { get; set; } | Obtiene o establece si admite pagos a beneficiarios identificados por la dirección de facturación, es decir, el [`Payee`](../../aspose.finance.ofx/payee). |
| [PaymentByPayeeId](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbypayeeid) { get; set; } | Obtiene o establece si admite pagos a beneficiarios identificados por un ID de beneficiario suministrado por el servidor. |
| [PaymentByTransfer](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbytransfer) { get; set; } | Obtiene o establece si los pagos a beneficiarios identificados por cuenta de destino |
| [PostProcessWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/postprocesswindow) { get; set; } | Obtiene o establece el número de días después de que una transacción se procesa en los que está accesible para consultas de estado. |
| [ProcessingDaysOffs](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingdaysoffs) { get; set; } | Obtiene o establece los días de la semana en los que no se realiza procesamiento. |
| [ProcessingEndTime](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingendtime) { get; set; } | Obtiene o establece la hora del día en que finaliza el procesamiento del día. |
| [StatusViaMods](../../aspose.finance.ofx.profile/billpaymessagesetv1/statusviamods) { get; set; } | Si es verdadero, el servidor admite la comunicación de cambios de estado de pagos iniciados por el servidor mediante el mensaje !:PaymentModResponse. |
| [TransferDaysWithdraw](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdayswithdraw) { get; set; } | Obtiene o establece el número de días antes de la fecha de procesamiento en que se retiran los fondos para el pago por transferencia. |
| [TransferDefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdefaultdaystopay) { get; set; } | Obtiene o establece el número predeterminado de días para pagar por transferencia. |

### Ver también

* class [AbstractMessageSetVersion](../abstractmessagesetversion)
* namespace [Aspose.Finance.Ofx.Profile](../../aspose.finance.ofx.profile)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
