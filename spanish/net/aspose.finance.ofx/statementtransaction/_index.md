---
title: "StatementTransaction"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Esta clase describe una única transacción. Identifica el tipo de la transacción y la fecha en que se registró. La clase también puede proporcionar información adicional para ayudar al cliente a reconocer la transacción, número de cheque, nombre del beneficiario y memo. La transacción puede tener un Código Industrial Estándar que un cliente puede usar para categorizar la transacción."
type: docs
weight: 5730
url: /es/net/aspose.finance.ofx/statementtransaction/
---
## StatementTransaction class

Esta clase describe una única transacción. Identifica el tipo de la transacción y la fecha en que se registró. La clase también puede proporcionar información adicional para ayudar al cliente a reconocer la transacción: número de cheque, nombre del beneficiario y memo. La transacción puede tener un Código Industrial Estándar que el cliente puede usar para categorizar la transacción.

```csharp
public class StatementTransaction
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [StatementTransaction](statementtransaction)() | Inicializa una nueva instancia de la clase [`StatementTransaction`](../statementtransaction). |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [AccountTo](../../aspose.finance.ofx/statementtransaction/accountto) { get; set; } | Obtiene o establece la cuenta de destino, [`BankAccount`](../bankaccount) o [`CreditCardAccount`](../creditcardaccount). |
| [AvailableDate](../../aspose.finance.ofx/statementtransaction/availabledate) { get; set; } | Obtiene o establece la fecha en que los fondos están disponibles (fecha de valor). |
| [CheckNumber](../../aspose.finance.ofx/statementtransaction/checknumber) { get; set; } | Obtiene o establece el número de cheque. |
| [CorrectFinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/correctfinancialinstitutiontransactionid) { get; set; } | Obtiene o establece el ID de la transacción corregida. Si está presente, el FinancialInstitutionTransactionId de una transacción enviada previamente que es corregida por este registro. |
| [CorrectiveAction](../../aspose.finance.ofx/statementtransaction/correctiveaction) { get; set; } | Obtiene o establece la acción correctiva. |
| [Currency](../../aspose.finance.ofx/statementtransaction/currency) { get; set; } | Obtiene o establece el [`Currency`](./currency). |
| [ExtendedName](../../aspose.finance.ofx/statementtransaction/extendedname) { get; set; } | Obtiene o establece el nombre extendido del beneficiario o la descripción de la transacción. |
| [FinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/financialinstitutiontransactionid) { get; set; } | Obtiene o establece el ID de la transacción emitido por la institución financiera. |
| [ImageDatas](../../aspose.finance.ofx/statementtransaction/imagedatas) { get; set; } | Obtiene o establece la colección de [`ImageData`](../imagedata). |
| [Investment401kSource](../../aspose.finance.ofx/statementtransaction/investment401ksource) { get; set; } | Obtiene o establece la fuente de efectivo para esta transacción. |
| [Memo](../../aspose.finance.ofx/statementtransaction/memo) { get; set; } | Obtiene o establece la información adicional. |
| [Name](../../aspose.finance.ofx/statementtransaction/name) { get; set; } | Obtiene o establece el nombre del beneficiario o la descripción de la transacción. |
| [OriginCurrency](../../aspose.finance.ofx/statementtransaction/origincurrency) { get; set; } | Obtiene o establece el origen de la [`Currency`](./currency). |
| [Payee](../../aspose.finance.ofx/statementtransaction/payee) { get; set; } | Obtiene o establece el [`Payee`](./payee). |
| [PayeeId](../../aspose.finance.ofx/statementtransaction/payeeid) { get; set; } | Obtiene o establece el identificador del beneficiario si está disponible. |
| [PostedDate](../../aspose.finance.ofx/statementtransaction/posteddate) { get; set; } | Obtiene o establece la fecha en que la transacción se registró en la cuenta. |
| [ReferenceNumber](../../aspose.finance.ofx/statementtransaction/referencenumber) { get; set; } | Obtiene o establece el número de referencia que identifica de forma única la transacción. |
| [ServerTransactionId](../../aspose.finance.ofx/statementtransaction/servertransactionid) { get; set; } | Obtiene o establece el ID de transacción asignado por el servidor. |
| [StandardIndustrialCode](../../aspose.finance.ofx/statementtransaction/standardindustrialcode) { get; set; } | Obtiene o establece el Código Industrial Estándar. |
| [TransactionAmount](../../aspose.finance.ofx/statementtransaction/transactionamount) { get; set; } | Obtiene o establece el monto de la transacción. |
| [TransactionType](../../aspose.finance.ofx/statementtransaction/transactiontype) { get; set; } | Obtiene o establece el tipo de transacción. |
| [UserDate](../../aspose.finance.ofx/statementtransaction/userdate) { get; set; } | Obtiene o establece la fecha en que el usuario inició la transacción, si se conoce. |

### Ver también

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
