---
title: "SetLicense"
second_title: "Aspose.Finance för .NET API-referens"
description: "Licensierar komponenten."
type: docs
weight: 20
url: /sv/net/aspose.finance/license/setlicense/
---
## SetLicense(string) {#setlicense_1}

Licensierar komponenten.

```csharp
public void SetLicense(string licenseName)
```

### Anmärkningar

Försöker hitta licensen på följande platser:

1. Explicit sökväg.

2. Mappen som innehåller Aspose component assembly.

3. Mappen som innehåller klientens anropande assembly.

4. Mappen som innehåller entry (startup) assembly.

5. En inbäddad resurs i klientens anropande assembly.

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. Explicit sökväg.

2. En inbäddad resurs i klientens anropande assembly.

2. Den aktuella arbetskatalogen för java-applikationen.

3. Mappen som innehåller Aspose component JAR-fil.

4. Mappen som innehåller klientens anropande JAR-fil.

### Exempel

I det här exemplet kommer ett försök att hitta en licensfil med namnet MyLicense.lic i mappen som innehåller komponenten, i mappen som innehåller den anropande sammansättningen, i mappen för startsammanställningen och sedan i de inbäddade resurserna för den anropande sammansättningen.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As License = New License
license.SetLicense("MyLicense.lic")
```

komponentens jar-fil:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

Kan vara ett fullständigt eller kort filnamn eller namn på en inbäddad resurs. Använd en tom sträng för att växla till utvärderingsläge.

### Se även

* class [License](../../license)
* namespace [Aspose.Finance](../../license)
* assembly [Aspose.Finance](../../../)

---

## SetLicense(Stream) {#setlicense}

Licensierar komponenten.

```csharp
public void SetLicense(Stream stream)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| ström | Ström | En ström som innehåller licensen. |

### Anmärkningar

Använd den här metoden för att läsa in en licens från en ström.

### Exempel

```csharp
[C#]

License license = new License();
license.SetLicense(myStream);


[Visual Basic]

Dim license as License = new License
license.SetLicense(myStream)

License license = new License();
license.setLicense(myStream);
```

### Se även

* class [License](../../license)
* namespace [Aspose.Finance](../../license)
* assembly [Aspose.Finance](../../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
