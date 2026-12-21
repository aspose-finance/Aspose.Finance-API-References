---
title: "SignonInfo"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Clase de información de inicio de sesión."
type: docs
weight: 4790
url: /es/net/aspose.finance.ofx.profile/signoninfo/
---
## SignonInfo class

Clase de información de inicio de sesión.

```csharp
public class SignonInfo
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [SignonInfo](signoninfo)() | Inicializa una nueva instancia de la clase [`SignonInfo`](../signoninfo). |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [AccessTokenRequire](../../aspose.finance.ofx.profile/signoninfo/accesstokenrequire) { get; set; } | Obtiene o establece si el servidor requiere ACCESSTOKEN para todas las solicitudes, excepto el perfil. |
| [AuthTokenFirst](../../aspose.finance.ofx.profile/signoninfo/authtokenfirst) { get; set; } | Obtiene o establece si el servidor requiere que los clientes envíen AUTHTOKEN como parte del primer inicio de sesión. |
| [AuthTokenInfoUrl](../../aspose.finance.ofx.profile/signoninfo/authtokeninfourl) { get; set; } | Obtiene o establece la URL donde la información de AUTHTOKEN es proporcionada por la institución que opera el servidor OFX. |
| [AuthTokenLabel](../../aspose.finance.ofx.profile/signoninfo/authtokenlabel) { get; set; } | Obtiene o establece la etiqueta de texto para el AUTHTOKEN. |
| [CaseSensitive](../../aspose.finance.ofx.profile/signoninfo/casesensitive) { get; set; } | Obtiene o establece si la contraseña distingue entre mayúsculas y minúsculas. |
| [ChangePinFirst](../../aspose.finance.ofx.profile/signoninfo/changepinfirst) { get; set; } | Obtiene o establece si el servidor requiere que los clientes cambien la contraseña de usuario como parte del primer inicio de sesión. |
| [CharType](../../aspose.finance.ofx.profile/signoninfo/chartype) { get; set; } | Obtiene o establece el tipo de caracteres permitidos en la contraseña. |
| [ClientuidRequire](../../aspose.finance.ofx.profile/signoninfo/clientuidrequire) { get; set; } | Obtiene o establece si se requiere CLIENTUID. |
| [Max](../../aspose.finance.ofx.profile/signoninfo/max) { get; set; } | Obtiene o establece el número máximo de caracteres de la contraseña |
| [MFAChallengeFirst](../../aspose.finance.ofx.profile/signoninfo/mfachallengefirst) { get; set; } | Obtiene o establece si se requiere que el cliente envíe MFACHALLENGERQ como parte del primer inicio de sesión, antes de enviar cualquier otra solicitud. |
| [MFAChallengeSupport](../../aspose.finance.ofx.profile/signoninfo/mfachallengesupport) { get; set; } | Obtiene o establece si el servidor admite la funcionalidad MFACHALLENGE. |
| [Min](../../aspose.finance.ofx.profile/signoninfo/min) { get; set; } | Obtiene o establece el número mínimo de caracteres de la contraseña. |
| [Pinch](../../aspose.finance.ofx.profile/signoninfo/pinch) { get; set; } | Obtiene o establece si el servidor admite solicitudes de cambio de PIN. |
| [SignonRealm](../../aspose.finance.ofx.profile/signoninfo/signonrealm) { get; set; } | Obtiene o establece el identificador de este dominio. |
| [Spaces](../../aspose.finance.ofx.profile/signoninfo/spaces) { get; set; } | Obtiene o establece si se permiten espacios además de esos caracteres. |
| [Special](../../aspose.finance.ofx.profile/signoninfo/special) { get; set; } | Obtiene o establece si se permiten caracteres especiales además de esos caracteres. |
| [UserCredential1Label](../../aspose.finance.ofx.profile/signoninfo/usercredential1label) { get; set; } | Obtiene o establece el mensaje de texto para la credencial de usuario. Si está presente, se requiere una tercera credencial (USERCRED1) además de USERID y USERPASS. |
| [UserCredential2Label](../../aspose.finance.ofx.profile/signoninfo/usercredential2label) { get; set; } | Obtiene o establece el mensaje de texto para la credencial de usuario. Si está presente, se requiere una cuarta credencial (USERCRED2) además de USERID, USERPASS y USERCRED1. Si está presente, también debe estar presente UserCredential1Label. |

### Ver también

* namespace [Aspose.Finance.Ofx.Profile](../../aspose.finance.ofx.profile)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
