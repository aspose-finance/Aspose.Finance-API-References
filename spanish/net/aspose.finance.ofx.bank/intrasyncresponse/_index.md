---
title: "IntraSyncResponse"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Clase de respuesta de sincronización de transacción intrabancaria."
type: docs
weight: 500
url: /es/net/aspose.finance.ofx.bank/intrasyncresponse/
---
## IntraSyncResponse class

Clase de respuesta de sincronización de transacción intrabancaria.

```csharp
public class IntraSyncResponse : AbstractSyncResponse
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [IntraSyncResponse](intrasyncresponse)() | Inicializa una nueva instancia de la clase [`IntraSyncResponse`](../intrasyncresponse). |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/intrasyncresponse/accountfrom) { get; set; } | Obtiene o establece el origen de [`BankAccount`](../../aspose.finance.ofx/bankaccount) o [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) o [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [IntraTransactionResponses](../../aspose.finance.ofx.bank/intrasyncresponse/intratransactionresponses) { get; set; } | Obtiene o establece la colección de [`IntraTransactionResponse`](../intratransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Sí si el token en la solicitud de sincronización es más antiguo que la primera entrada en la tabla de historial del servidor. En este caso, se han perdido algunas respuestas. No si el token en la solicitud de sincronización es más reciente o coincide con un token en la tabla de historial del servidor. |
| [OfxExtension](../../aspose.finance.ofx.bank/intrasyncresponse/ofxextension) { get; set; } | Obtiene o establece el [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Obtiene o establece el nuevo token de sincronización. |

### Ver también

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
