---
title: "CharacterData"
second_title: "Aspose.Finance .NET के लिए API संदर्भ"
description: "CharacterData Node को विस्तारित करता है और DOM में कैरेक्टर डेटा तक पहुँचने के लिए एट्रिब्यूट और मेथड्स का सेट प्रदान करता है।"
type: docs
weight: 6670
url: /hi/net/aspose.finance.xbrl.dom/characterdata/
---
## CharacterData class

CharacterData Node को विस्तारित करता है और DOM में कैरेक्टर डेटा तक पहुँचने के लिए एट्रिब्यूट और मेथड्स का सेट प्रदान करता है।

```csharp
public abstract class CharacterData : Node
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | इस नोड का एब्सोल्यूट बेस URI प्राप्त करता है या यदि इम्प्लीमेंटेशन एब्सोल्यूट URI प्राप्त नहीं कर सका तो null लौटाता है। |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | चाइल्ड नोड्स प्राप्त करता है। |
| [Data](../../aspose.finance.xbrl.dom/characterdata/data) { get; set; } | इस इंटरफ़ेस को लागू करने वाले नोड का कैरेक्टर डेटा प्राप्त करता है या सेट करता है। |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | इस नोड का पहला चाइल्ड प्राप्त करता है। यदि ऐसा कोई नोड नहीं है, तो यह null लौटाता है। |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | इस नोड के कोई चाइल्ड हैं या नहीं, यह प्राप्त करता है। |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | इस नोड का अंतिम चाइल्ड प्राप्त करता है। यदि ऐसा कोई नोड नहीं है, तो यह null लौटाता है। |
| [Length](../../aspose.finance.xbrl.dom/characterdata/length) { get; } | डेटा के माध्यम से उपलब्ध 16-बिट इकाइयों की संख्या प्राप्त करता है। यह शून्य हो सकता है, अर्थात् CharacterData नोड खाली हो सकते हैं। |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | इस नोड के योग्य नाम का स्थानीय भाग प्राप्त करता है। |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | इस नोड का नेमस्पेस URI प्राप्त करता है। |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | इस नोड के तुरंत बाद वाले नोड को प्राप्त करता है। यदि ऐसा कोई नोड नहीं है, तो यह null लौटाता है। |
| abstract [NodeName](../../aspose.finance.xbrl.dom/node/nodename) { get; } | नोड के प्रकार के आधार पर नोड का नाम प्राप्त करता है। |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | नोड का टाइप प्राप्त करता है। |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | इस नोड का वैल्यू प्राप्त करता है या सेट करता है, उसके टाइप के आधार पर। |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | इस नोड से जुड़ा डॉक्यूमेंट ऑब्जेक्ट प्राप्त करता है। |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | पैरेंट नोड प्राप्त करता है। |
| virtual [Prefix](../../aspose.finance.xbrl.dom/node/prefix) { get; set; } | इस नोड का नेमस्पेस उपसर्ग प्राप्त करता है या सेट करता है। |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | इस नोड से तुरंत पहले वाले नोड को प्राप्त करता है। यदि ऐसा कोई नोड नहीं है, तो यह null लौटाता है। |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | इस नोड और उसके वंशजों की पाठ सामग्री प्राप्त करता है या सेट करता है। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | इस नोड के बच्चों की सूची के अंत में newChild नोड को जोड़ता है। |
| virtual [AppendData](../../aspose.finance.xbrl.dom/characterdata/appenddata)(string) | स्ट्रिंग को नोड के कैरेक्टर डेटा के अंत में जोड़ता है। |
| virtual [DeleteData](../../aspose.finance.xbrl.dom/characterdata/deletedata)(int, int) | नोड से सामग्री की एक सीमा को हटाता है। |
| virtual [InsertData](../../aspose.finance.xbrl.dom/characterdata/insertdata)(int, string) | निर्दिष्ट ऑफसेट पर स्ट्रिंग डालता है। |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | old child द्वारा संकेतित चाइल्ड नोड को बच्चों की सूची से हटाता है। |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | बच्चों की सूची में चाइल्ड नोड old child को new child से बदलता है, और पुराने चाइल्ड नोड को लौटाता है। |
| virtual [ReplaceData](../../aspose.finance.xbrl.dom/characterdata/replacedata)(int, int, string) | निर्दिष्ट ऑफसेट से शुरू होने वाले अक्षरों को निर्दिष्ट स्ट्रिंग से बदलता है। |
| virtual [Substring](../../aspose.finance.xbrl.dom/characterdata/substring)(int, int) | नोड से डेटा की एक सीमा निकालता है। |

### साथ ही देखें

* class [Node](../node)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- संपादित न करें: xmldocmd द्वारा उत्पन्न Aspose.Finance.dll के लिए -->
