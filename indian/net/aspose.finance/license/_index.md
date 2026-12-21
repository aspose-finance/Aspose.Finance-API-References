---
title: "लाइसेंस"
second_title: "Aspose.Finance .NET के लिए API संदर्भ"
description: "घटक को लाइसेंस करने के लिए विधियां प्रदान करता है।"
type: docs
weight: 10
url: /hi/net/aspose.finance/license/
---
## License class

घटक को लाइसेंस करने के लिए विधियां प्रदान करता है।

```csharp
public class License
```

## कन्स्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [License](license)() | इस वर्ग का नया उदाहरण प्रारंभ करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [SetLicense](../../aspose.finance/license/setlicense#setlicense)(Stream) | घटक को लाइसेंस देता है। |
| [SetLicense](../../aspose.finance/license/setlicense#setlicense_1)(string) | घटक को लाइसेंस देता है। |

### उदाहरण

इस उदाहरण में, घटक वाले फ़ोल्डर में, कॉलिंग असेंबली वाले फ़ोल्डर में, एंट्री असेंबली वाले फ़ोल्डर में, और फिर कॉलिंग असेंबली के एम्बेडेड संसाधनों में MyLicense.lic नामक लाइसेंस फ़ाइल खोजने का प्रयास किया जाएगा।

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

घटक जार फ़ाइल:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### साथ ही देखें

* namespace [Aspose.Finance](../../aspose.finance)
* assembly [Aspose.Finance](../../)

<!-- संपादित न करें: xmldocmd द्वारा उत्पन्न Aspose.Finance.dll के लिए -->
