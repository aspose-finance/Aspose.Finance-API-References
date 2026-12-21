---
title: "Licens"
second_title: "Aspose.Finance för .NET API-referens"
description: "Tillhandahåller metoder för att licensiera komponenten."
type: docs
weight: 10
url: /sv/net/aspose.finance/license/
---
## License class

Tillhandahåller metoder för att licensiera komponenten.

```csharp
public class License
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [License](license)() | Initierar en ny instans av denna klass. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [SetLicense](../../aspose.finance/license/setlicense#setlicense)(Stream) | Licensierar komponenten. |
| [SetLicense](../../aspose.finance/license/setlicense#setlicense_1)(string) | Licensierar komponenten. |

### Exempel

I det här exemplet kommer ett försök att hitta en licensfil med namnet MyLicense.lic i mappen som innehåller komponenten, i mappen som innehåller den anropande sammansättningen, i mappen för startsammanställningen och sedan i de inbäddade resurserna för den anropande sammansättningen.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

komponentens jar-fil:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### Se även

* namespace [Aspose.Finance](../../aspose.finance)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
