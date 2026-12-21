---
title: "मापी गई"
second_title: "Aspose.Finance .NET के लिए API संदर्भ"
description: "मीटर की कुंजी सेट करने के लिए विधियां प्रदान करता है।"
type: docs
weight: 20
url: /hi/net/aspose.finance/metered/
---
## Metered class

मीटर की कुंजी सेट करने के लिए विधियां प्रदान करता है।

```csharp
public class Metered
```

## कन्स्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [Metered](metered)() | इस वर्ग का नया उदाहरण प्रारंभ करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [SetMeteredKey](../../aspose.finance/metered/setmeteredkey)(string, string) | मापी गई सार्वजनिक और निजी कुंजी सेट करता है |
| static [GetConsumptionCredit](../../aspose.finance/metered/getconsumptioncredit)() | उपभोग क्रेडिट प्राप्त करता है |
| static [GetConsumptionQuantity](../../aspose.finance/metered/getconsumptionquantity)() | उपभोग फ़ाइल आकार प्राप्त करता है |

### उदाहरण

इस उदाहरण में, मापी गई सार्वजनिक और निजी कुंजी सेट करने का प्रयास किया जाएगा

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

घटक जार फ़ाइल:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### साथ ही देखें

* namespace [Aspose.Finance](../../aspose.finance)
* assembly [Aspose.Finance](../../)

<!-- संपादित न करें: xmldocmd द्वारा उत्पन्न Aspose.Finance.dll के लिए -->
