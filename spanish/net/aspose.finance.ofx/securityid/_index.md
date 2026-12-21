---
title: "SecurityId"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Los valores deben identificarse de manera consistente para permitir que las aplicaciones cliente preparen informes de inversión precisos en todas las cuentas de inversión del usuario, incluso en múltiples instituciones financieras. En este momento ni el nombre del valor ni su símbolo están estandarizados. Por lo tanto, OFX utiliza números CUSIP, un identificador alfanumérico único de 9 dígitos, para identificar valores. Los números CUSIP están disponibles para la gran mayoría de los valores negociados hoy, incluidos aquellos sin símbolos, como los bonos. Para un valor que no tiene un CUSIP, una institución financiera debe seguir el procedimiento estándar de asignar un CUSIP utilizándose a sí misma como emisora para evitar conflictos con cualquier otro CUSIP."
type: docs
weight: 5230
url: /es/net/aspose.finance.ofx/securityid/
---
## SecurityId class

Los valores deben identificarse de manera consistente para permitir que las aplicaciones cliente preparen informes de inversión precisos en todas las cuentas de inversión del usuario, incluso en múltiples instituciones financieras. En este momento, ni el nombre del valor ni su símbolo están estandarizados. Por lo tanto, OFX utiliza números CUSIP (un identificador alfanumérico único de 9 dígitos) para identificar valores. Los números CUSIP están disponibles para la gran mayoría de los valores negociados hoy, incluidos aquellos sin símbolos, como los bonos. Para un valor que no tenga un CUSIP, una institución financiera debe seguir el procedimiento estándar de asignar un CUSIP utilizándose a sí misma como emisor para evitar conflictos con cualquier otro CUSIP.

```csharp
public class SecurityId
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [SecurityId](securityid)() | Inicializa una nueva instancia de la clase [`SecurityId`](../securityid). |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [UniqueId](../../aspose.finance.ofx/securityid/uniqueid) { get; set; } | Obtiene o establece el identificador único para el valor. CUSIP para instituciones financieras de EE. UU. |
| [UniqueIdType](../../aspose.finance.ofx/securityid/uniqueidtype) { get; set; } | Obtiene o establece el nombre del estándar utilizado para identificar el valor, p.ej., “CUSIP” para instituciones financieras en los Estados Unidos. |

### Ver también

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
