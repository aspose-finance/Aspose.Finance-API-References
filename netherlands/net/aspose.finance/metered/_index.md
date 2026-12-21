---
title: "Gemeten"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Biedt methoden om de metered sleutel in te stellen."
type: docs
weight: 20
url: /nl/net/aspose.finance/metered/
---
## Metered class

Biedt methoden om de metered sleutel in te stellen.

```csharp
public class Metered
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Metered](metered)() | Initialiseert een nieuw exemplaar van deze klasse. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [SetMeteredKey](../../aspose.finance/metered/setmeteredkey)(string, string) | Stelt de gemeten openbare en privésleutel in |
| static [GetConsumptionCredit](../../aspose.finance/metered/getconsumptioncredit)() | Haalt verbruikskrediet op |
| static [GetConsumptionQuantity](../../aspose.finance/metered/getconsumptionquantity)() | Haalt de bestandsgrootte van het verbruik op |

### Voorbeelden

In dit voorbeeld wordt geprobeerd de gemeten openbare en privésleutel in te stellen

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

het component‑jar‑bestand:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Zie ook

* namespace [Aspose.Finance](../../aspose.finance)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
