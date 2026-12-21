---
title: "Node"
second_title: "Aspose.Finance .NET के लिए API संदर्भ"
description: "Node क्लास पूरे Document ऑब्जेक्ट मॉडल के लिए प्राथमिक डेटा टाइप है। यह दस्तावेज़ वृक्ष में एक एकल नोड का प्रतिनिधित्व करता है।"
type: docs
weight: 7460
url: /hi/net/aspose.finance.xbrl.dom/node/
---
## Node class

Node क्लास पूरे Document ऑब्जेक्ट मॉडल के लिए प्राथमिक डेटा टाइप है। यह दस्तावेज़ वृक्ष में एक एकल नोड का प्रतिनिधित्व करता है।

```csharp
public abstract class Node
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | इस नोड का एब्सोल्यूट बेस URI प्राप्त करता है या यदि इम्प्लीमेंटेशन एब्सोल्यूट URI प्राप्त नहीं कर सका तो null लौटाता है। |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | चाइल्ड नोड्स प्राप्त करता है। |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | इस नोड का पहला चाइल्ड प्राप्त करता है। यदि ऐसा कोई नोड नहीं है, तो यह null लौटाता है। |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | इस नोड के कोई चाइल्ड हैं या नहीं, यह प्राप्त करता है। |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | इस नोड का अंतिम चाइल्ड प्राप्त करता है। यदि ऐसा कोई नोड नहीं है, तो यह null लौटाता है। |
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
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | old child द्वारा संकेतित चाइल्ड नोड को बच्चों की सूची से हटाता है। |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | बच्चों की सूची में चाइल्ड नोड old child को new child से बदलता है, और पुराने चाइल्ड नोड को लौटाता है। |

## Fields

| नाम | विवरण |
| --- | --- |
| const [COMMENT_NODE](../../aspose.finance.xbrl.dom/node/comment_node) | कमेंट नोड प्रकार। |
| const [DOCUMENT_NODE](../../aspose.finance.xbrl.dom/node/document_node) | डॉक्यूमेंट नोड प्रकार। |
| const [DOCUMENT_TYPE_NODE](../../aspose.finance.xbrl.dom/node/document_type_node) | डॉक्यूमेंट टाइप नोड प्रकार। |
| const [ELEMENT_NODE](../../aspose.finance.xbrl.dom/node/element_node) | एलिमेंट नोड प्रकार। |
| const [PROCESSING_INSTRUCTION_NODE](../../aspose.finance.xbrl.dom/node/processing_instruction_node) | प्रोसेसिंग इंस्ट्रक्शन नोड प्रकार। |
| const [TEXT_NODE](../../aspose.finance.xbrl.dom/node/text_node) | टेक्स्ट नोड प्रकार। |

### साथ ही देखें

* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- संपादित न करें: xmldocmd द्वारा उत्पन्न Aspose.Finance.dll के लिए -->
