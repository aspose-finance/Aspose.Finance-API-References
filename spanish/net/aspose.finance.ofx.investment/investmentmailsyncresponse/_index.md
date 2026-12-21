---
title: "InvestmentMailSyncResponse"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Clase de respuesta de sincronización de correo electrónico de inversión."
type: docs
weight: 3010
url: /es/net/aspose.finance.ofx.investment/investmentmailsyncresponse/
---
## InvestmentMailSyncResponse class

Clase de respuesta de sincronización de correo electrónico de inversión.

```csharp
public class InvestmentMailSyncResponse : AbstractSyncResponse
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [InvestmentMailSyncResponse](investmentmailsyncresponse)() | Inicializa una nueva instancia de la clase [`InvestmentMailSyncResponse`](../investmentmailsyncresponse). |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [InvestmentAccountFrom](../../aspose.finance.ofx.investment/investmentmailsyncresponse/investmentaccountfrom) { get; set; } | Obtiene o establece el origen de [`InvestmentAccount`](../../aspose.finance.ofx/investmentaccount). |
| [InvestmentMailTransactionResponses](../../aspose.finance.ofx.investment/investmentmailsyncresponse/investmentmailtransactionresponses) { get; set; } | Obtiene o establece la colección de [`InvestmentMailTransactionResponse`](../investmentmailtransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Sí si el token en la solicitud de sincronización es más antiguo que la primera entrada en la tabla de historial del servidor. En este caso, se han perdido algunas respuestas. No si el token en la solicitud de sincronización es más reciente o coincide con un token en la tabla de historial del servidor. |
| [OfxExtension](../../aspose.finance.ofx.investment/investmentmailsyncresponse/ofxextension) { get; set; } | Obtiene o establece el [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Obtiene o establece el nuevo token de sincronización. |

### Ver también

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Investment](../../aspose.finance.ofx.investment)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
