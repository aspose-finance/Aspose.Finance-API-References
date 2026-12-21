---
title: "InterSyncRequest"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Clase de solicitud de sincronización de transacción interbancaria."
type: docs
weight: 2460
url: /es/net/aspose.finance.ofx.intertransfer/intersyncrequest/
---
## InterSyncRequest class

Clase de solicitud de sincronización de transacción interbancaria.

```csharp
public class InterSyncRequest : AbstractSyncRequest
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [InterSyncRequest](intersyncrequest)() | Inicializa una nueva instancia de la clase [`InterSyncRequest`](../intersyncrequest). |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.intertransfer/intersyncrequest/accountfrom) { get; set; } | Obtiene o establece el origen de [`BankAccount`](../../aspose.finance.ofx/bankaccount) o [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) o [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [InterTransactionRequests](../../aspose.finance.ofx.intertransfer/intersyncrequest/intertransactionrequests) { get; set; } | Obtiene o establece la colección de [`InterTransactionRequest`](../intertransactionrequest). |
| [OfxExtension](../../aspose.finance.ofx.intertransfer/intersyncrequest/ofxextension) { get; set; } | Obtiene o establece el [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Refresh](../../aspose.finance.ofx/abstractsyncrequest/refresh) { get; set; } | Obtiene o establece si se solicita la actualización del estado actual. |
| [RejectIfMisssing](../../aspose.finance.ofx/abstractsyncrequest/rejectifmisssing) { get; set; } | Si es así, no procese solicitudes si el token del cliente está desactualizado. |
| [Token](../../aspose.finance.ofx/abstractsyncrequest/token) { get; set; } | Obtiene o establece el token. |
| [TokenOnly](../../aspose.finance.ofx/abstractsyncrequest/tokenonly) { get; set; } | Obtiene o establece si se solicita solo el token actual sin el historial. |

### Ver también

* class [AbstractSyncRequest](../../aspose.finance.ofx/abstractsyncrequest)
* namespace [Aspose.Finance.Ofx.InterTransfer](../../aspose.finance.ofx.intertransfer)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
