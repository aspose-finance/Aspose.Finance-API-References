---
title: "XbrlInstance"
second_title: "Aspose.Finance .NET के लिए API संदर्भ"
description: "XBRL instance एक XML अंश है जिसकी मूल तत्व में xbrl टैग होता है। XBRL instance व्यावसायिक रिपोर्ट तथ्यों को शामिल करता है, जहाँ प्रत्येक तथ्य उनके सहायक DTS में परिभाषित Concept./concept से मेल खाता है। XBRL instance additionally contexts और units भी शामिल करता है जो instance में तथ्यों की व्याख्या के लिए आवश्यक अतिरिक्त जानकारी प्रदान करते हैं।"
type: docs
weight: 8250
url: /hi/net/aspose.finance.xbrl/xbrlinstance/
---
## XbrlInstance class

XBRL instance एक XML अंश है जिसकी मूल तत्व में xbrl टैग है। XBRL instance व्यावसायिक रिपोर्ट तथ्यों को शामिल करता है, जहाँ प्रत्येक तथ्य उनके सहायक DTS में परिभाषित [`Concept`](../concept) से मेल खाता है। XBRL instance additionally contexts और units भी शामिल करता है जो instance में तथ्यों की व्याख्या के लिए आवश्यक अतिरिक्त जानकारी प्रदान करते हैं।

```csharp
public class XbrlInstance
```

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl/xbrlinstance/arcrolereferences) { get; set; } | XBRL instance में [`ArcroleReference`](../arcrolereference) वस्तुओं के संग्रह को प्राप्त करता है या सेट करता है। |
| [Contexts](../../aspose.finance.xbrl/xbrlinstance/contexts) { get; set; } | XBRL instance में [`Context`](../context) वस्तुओं के संग्रह को प्राप्त करता है या सेट करता है। |
| [Facts](../../aspose.finance.xbrl/xbrlinstance/facts) { get; } | XBRL instance में [`Fact`](../fact) वस्तुओं का संग्रह प्राप्त करता है। |
| [FootnoteLinks](../../aspose.finance.xbrl/xbrlinstance/footnotelinks) { get; set; } | XBRL instance में [`FootnoteLink`](../footnotelink) वस्तुओं के संग्रह को प्राप्त करता है या सेट करता है। |
| [Items](../../aspose.finance.xbrl/xbrlinstance/items) { get; } | XBRL instance में [`Item`](../item) वस्तुओं का संग्रह प्राप्त करता है। |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/xbrlinstance/linkbaserefcollection) { get; } | प्राप्त करता है [`LinkbaseRefCollection`](./linkbaserefcollection) को [`XbrlInstance`](../xbrlinstance) में। |
| [RoleReferences](../../aspose.finance.xbrl/xbrlinstance/rolereferences) { get; set; } | XBRL instance में [`RoleReference`](../rolereference) ऑब्जेक्ट्स का संग्रह प्राप्त करता है या सेट करता है। |
| [SchemaLocation](../../aspose.finance.xbrl/xbrlinstance/schemalocation) { get; set; } | स्कीमा स्थान प्राप्त करता है या सेट करता है |
| [SchemaRefs](../../aspose.finance.xbrl/xbrlinstance/schemarefs) { get; } | SchemaRef संग्रह प्राप्त करता है। |
| [Units](../../aspose.finance.xbrl/xbrlinstance/units) { get; set; } | XBRL instance में [`Unit`](../unit) ऑब्जेक्ट्स का संग्रह प्राप्त करता है या सेट करता है। |
| [ValidationErrors](../../aspose.finance.xbrl/xbrlinstance/validationerrors) { get; } | वैलिडेशन त्रुटियों का संग्रह प्राप्त करता है। |
| [XbrlDocument](../../aspose.finance.xbrl/xbrlinstance/xbrldocument) { get; } | इस instance को शामिल करने वाला [`XbrlDocument`](./xbrldocument) प्राप्त करें। |

## विधियाँ

| नाम | विवरण |
| --- | --- |
| [CreateElement](../../aspose.finance.xbrl/xbrlinstance/createelement)(string, string, string) | एक नया तत्व बनाएं। |
| [GetAllLinkbaseRefCollections](../../aspose.finance.xbrl/xbrlinstance/getalllinkbaserefcollections)() | xbrl instance और स्कीमा रेफ़रेंसेज़ में सभी linkbase रेफ़रेंस संग्रह प्राप्त करें। |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getarcroletypebyuri)(string) | निर्दिष्ट uri वाला ArcroleType प्राप्त करता है। |
| [GetConceptById](../../aspose.finance.xbrl/xbrlinstance/getconceptbyid)(string) | निर्दिष्ट आईडी वाला अवधारणा प्राप्त करता है। |
| [GetConceptByLoc](../../aspose.finance.xbrl/xbrlinstance/getconceptbyloc)(Loc) | स्थानीयकर्ता द्वारा अवधारणा प्राप्त करता है। |
| [GetConceptByName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyname)(string) | निर्दिष्ट नाम वाली अवधारणा प्राप्त करता है। |
| [GetConceptByUriAndName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyuriandname)(string, string) | निर्दिष्ट uri और नाम वाला कॉन्सेप्ट प्राप्त करता है। |
| [GetContextById](../../aspose.finance.xbrl/xbrlinstance/getcontextbyid)(string) | निर्दिष्ट id वाला संदर्भ (context) प्राप्त करता है। |
| [GetPresentationLinks](../../aspose.finance.xbrl/xbrlinstance/getpresentationlinks)(string, string) | xbrl instance में प्रस्तुति लिंक प्राप्त करता है। |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getroletypebyuri)(string) | निर्दिष्ट URI वाली RoleType प्राप्त करता है। |
| [GetUnitById](../../aspose.finance.xbrl/xbrlinstance/getunitbyid)(string) | निर्दिष्ट ID वाली इकाई प्राप्त करता है। |
| [IsValid](../../aspose.finance.xbrl/xbrlinstance/isvalid)() | जाँचता है कि यह XBRL instance वैध है या नहीं। |
| [Validate](../../aspose.finance.xbrl/xbrlinstance/validate)() | इस XBRL instance को वैध करता है। |

### साथ ही देखें

* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- संपादित न करें: xmldocmd द्वारा उत्पन्न Aspose.Finance.dll के लिए -->
