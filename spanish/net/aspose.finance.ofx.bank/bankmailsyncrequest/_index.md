---
title: "BankMailSyncRequest"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Clase de solicitud de sincronización de correo del banco."
type: docs
weight: 330
url: /es/net/aspose.finance.ofx.bank/bankmailsyncrequest/
---
## BankMailSyncRequest class

Clase de solicitud de sincronización de correo del banco.

```csharp
public class BankMailSyncRequest : AbstractSyncRequest
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [BankMailSyncRequest](bankmailsyncrequest)() | Inicializa una nueva instancia de [`BankMailSyncRequest`](../bankmailsyncrequest) clase. |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/bankmailsyncrequest/accountfrom) { get; set; } | Obtiene o establece el origen de [`BankAccount`](../../aspose.finance.ofx/bankaccount) o [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount). |
| [BankMailTransactionRequests](../../aspose.finance.ofx.bank/bankmailsyncrequest/bankmailtransactionrequests) { get; set; } | Obtiene o establece la colección de [`BankMailTransactionRequest`](../bankmailtransactionrequest). |
| [IncludeImages](../../aspose.finance.ofx.bank/bankmailsyncrequest/includeimages) { get; set; } | True si el cliente acepta correos con imágenes en el cuerpo del mensaje. False si el cliente no acepta correos con imágenes en el cuerpo del mensaje. |
| [OfxExtension](../../aspose.finance.ofx.bank/bankmailsyncrequest/ofxextension) { get; set; } | Obtiene o establece el [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Refresh](../../aspose.finance.ofx/abstractsyncrequest/refresh) { get; set; } | Obtiene o establece si se solicita la actualización del estado actual. |
| [RejectIfMisssing](../../aspose.finance.ofx/abstractsyncrequest/rejectifmisssing) { get; set; } | Si es así, no procese solicitudes si el token del cliente está desactualizado. |
| [Token](../../aspose.finance.ofx/abstractsyncrequest/token) { get; set; } | Obtiene o establece el token. |
| [TokenOnly](../../aspose.finance.ofx/abstractsyncrequest/tokenonly) { get; set; } | Obtiene o establece si se solicita solo el token actual sin el historial. |
| [UseHtml](../../aspose.finance.ofx.bank/bankmailsyncrequest/usehtml) { get; set; } | Verdadero si el cliente desea una respuesta HTML, Falso si el cliente desea texto plano. |

### Ver también

* class [AbstractSyncRequest](../../aspose.finance.ofx/abstractsyncrequest)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
