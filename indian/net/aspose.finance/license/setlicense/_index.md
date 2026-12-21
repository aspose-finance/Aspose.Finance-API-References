---
title: "SetLicense"
second_title: "Aspose.Finance .NET के लिए API संदर्भ"
description: "घटक को लाइसेंस देता है।"
type: docs
weight: 20
url: /hi/net/aspose.finance/license/setlicense/
---
## SetLicense(string) {#setlicense_1}

घटक को लाइसेंस देता है।

```csharp
public void SetLicense(string licenseName)
```

### टिप्पणियाँ

लाइसेंस को निम्नलिखित स्थानों में खोजने का प्रयास करता है:

1. स्पष्ट पथ।

2. वह फ़ोल्डर जिसमें Aspose घटक असेंबली शामिल है।

3. वह फ़ोल्डर जिसमें क्लाइंट की कॉलिंग असेंबली शामिल है।

4. वह फ़ोल्डर जिसमें एंट्री (स्टार्टअप) असेंबली शामिल है।

5. क्लाइंट की कॉलिंग असेंबली में एम्बेडेड रिसोर्स।

**Note:**On the .NET Compact Framework, tries to find the license only in these locations:

1. स्पष्ट पथ।

2. क्लाइंट की कॉलिंग असेंबली में एम्बेडेड रिसोर्स।

2. जावा एप्लिकेशन की वर्तमान कार्यशील डायरेक्टरी।

3. वह फ़ोल्डर जिसमें Aspose घटक JAR फ़ाइल शामिल है।

4. वह फ़ोल्डर जिसमें क्लाइंट की कॉलिंग JAR फ़ाइल शामिल है।

### उदाहरण

इस उदाहरण में, घटक वाले फ़ोल्डर में, कॉलिंग असेंबली वाले फ़ोल्डर में, एंट्री असेंबली वाले फ़ोल्डर में, और फिर कॉलिंग असेंबली के एम्बेडेड संसाधनों में MyLicense.lic नामक लाइसेंस फ़ाइल खोजने का प्रयास किया जाएगा।

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As License = New License
license.SetLicense("MyLicense.lic")
```

घटक जार फ़ाइल:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

पूरा या छोटा फ़ाइल नाम या एम्बेडेड रिसोर्स का नाम हो सकता है। मूल्यांकन मोड में स्विच करने के लिए खाली स्ट्रिंग का उपयोग करें।

### साथ ही देखें

* class [License](../../license)
* namespace [Aspose.Finance](../../license)
* assembly [Aspose.Finance](../../../)

---

## SetLicense(Stream) {#setlicense}

घटक को लाइसेंस देता है।

```csharp
public void SetLicense(Stream stream)
```

| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| स्ट्रीम | स्ट्रीम | एक स्ट्रीम जिसमें लाइसेंस शामिल है। |

### टिप्पणियाँ

स्ट्रीम से लाइसेंस लोड करने के लिए इस मेथड का उपयोग करें।

### उदाहरण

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

### साथ ही देखें

* class [License](../../license)
* namespace [Aspose.Finance](../../license)
* assembly [Aspose.Finance](../../../)

<!-- संपादित न करें: xmldocmd द्वारा उत्पन्न Aspose.Finance.dll के लिए -->
