---
title: "BillStatusCodeEnum"
second_title: "Aspose.Finance .NET के लिए API संदर्भ"
description: "बिल स्थिति कोड enum।"
type: docs
weight: 1470
url: /hi/net/aspose.finance.ofx.billerdelivery/billstatuscodeenum/
---
## BillStatusCodeEnum enumeration

बिल स्थिति कोड enum।

```csharp
public enum BillStatusCodeEnum
```

### Values

| नाम | Value | विवरण |
| --- | --- | --- |
| WITHDRAWN | `0` | बिल जारीकर्ता या प्रकाशक अब इस बिल को प्रदर्शित नहीं करना चाहता। |
| UNDELIVERABLE | `1` | उपभोक्ता को समय पर इस बिल को पहुँचाने के प्रयास विफल रहे हैं। इस स्थिति का आमतौर पर उपभोक्ता को बिल प्रस्तुत करते समय उपयोग नहीं किया जाता है। हालांकि, इस स्थिति का उपयोग करने वाले सूचनाएँ कई उपयोगी मामलों को कवर करती हैं। |
| NEW | `2` | सर्वर ने बिल को न तो क्लाइंट को और न ही क्लाइंट प्रॉक्सी को भेजा है। यह बिल का प्रारंभिक स्थिति कोड है। |
| DELIVERED | `3` | सर्वर ने बिल को क्लाइंट या क्लाइंट प्रॉक्सी में से किसी एक को भेज दिया है। |
| VIEWED | `4` | ग्राहक ने बिल देख लिया है। यह पूर्व स्थिति DELIVERED को दर्शाता है। |
| RETIRED | `5` | ग्राहक अब इस बिल को देखना नहीं चाहता। यह पूर्व स्थिति DELIVERED को दर्शाता है। |

### साथ ही देखें

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- संपादित न करें: xmldocmd द्वारा उत्पन्न Aspose.Finance.dll के लिए -->
