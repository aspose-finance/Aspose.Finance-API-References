---
title: "XbrlInstance"
second_title: "Aspose.Finance .NET için API Referansı"
description: "XBRL örneği, kök öğesi xbrl etiketi olan bir XML parçacığıdır. XBRL örneği, her bir gerçeğin destekleyici DTS'lerinde tanımlı bir Concept./concept'e karşılık geldiği iş raporu gerçeklerini içerir. XBRL örneği ayrıca, gerçekleri yorumlamak için gereken ek bilgileri sağlayan bağlamları ve birimleri de içerir."
type: docs
weight: 8250
url: /tr/net/aspose.finance.xbrl/xbrlinstance/
---
## XbrlInstance class

XBRL örneği, kök öğesi xbrl etiketi olan bir XML parçacığıdır. XBRL örneği, her bir gerçeğin destekleyici DTS'lerinde tanımlı bir [`Concept`](../concept)'e karşılık geldiği iş raporu gerçeklerini içerir. XBRL örneği ayrıca, gerçekleri yorumlamak için gereken ek bilgileri sağlayan bağlamları ve birimleri de içerir.

```csharp
public class XbrlInstance
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl/xbrlinstance/arcrolereferences) { get; set; } | XBRL örneğinde [`ArcroleReference`](../arcrolereference) nesnelerinin koleksiyonunu alır veya ayarlar. |
| [Contexts](../../aspose.finance.xbrl/xbrlinstance/contexts) { get; set; } | XBRL örneğinde [`Context`](../context) nesnelerinin koleksiyonunu alır veya ayarlar. |
| [Facts](../../aspose.finance.xbrl/xbrlinstance/facts) { get; } | XBRL örneğinde [`Fact`](../fact) nesnelerinin koleksiyonunu alır. |
| [FootnoteLinks](../../aspose.finance.xbrl/xbrlinstance/footnotelinks) { get; set; } | XBRL örneğinde [`FootnoteLink`](../footnotelink) nesnelerinin koleksiyonunu alır veya ayarlar. |
| [Items](../../aspose.finance.xbrl/xbrlinstance/items) { get; } | XBRL örneğinde [`Item`](../item) nesnelerinin koleksiyonunu alır. |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/xbrlinstance/linkbaserefcollection) { get; } | [`XbrlInstance`](../xbrlinstance) içinde [`LinkbaseRefCollection`](./linkbaserefcollection) öğesini alır. |
| [RoleReferences](../../aspose.finance.xbrl/xbrlinstance/rolereferences) { get; set; } | XBRL örneğinde [`RoleReference`](../rolereference) nesnelerinin koleksiyonunu alır veya ayarlar. |
| [SchemaLocation](../../aspose.finance.xbrl/xbrlinstance/schemalocation) { get; set; } | Şema konumunu alır veya ayarlar |
| [SchemaRefs](../../aspose.finance.xbrl/xbrlinstance/schemarefs) { get; } | SchemaRef koleksiyonunu alır. |
| [Units](../../aspose.finance.xbrl/xbrlinstance/units) { get; set; } | XBRL örneğinde [`Unit`](../unit) nesnelerinin koleksiyonunu alır veya ayarlar. |
| [ValidationErrors](../../aspose.finance.xbrl/xbrlinstance/validationerrors) { get; } | Doğrulama hatalarının koleksiyonunu alır. |
| [XbrlDocument](../../aspose.finance.xbrl/xbrlinstance/xbrldocument) { get; } | Bu örneği içeren [`XbrlDocument`](./xbrldocument) öğesini al. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [CreateElement](../../aspose.finance.xbrl/xbrlinstance/createelement)(string, string, string) | Yeni bir öğe oluştur. |
| [GetAllLinkbaseRefCollections](../../aspose.finance.xbrl/xbrlinstance/getalllinkbaserefcollections)() | xbrl örneğindeki ve şema referanslarındaki tüm linkbase referans koleksiyonlarını al. |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getarcroletypebyuri)(string) | Belirtilen uri'ye sahip ArcroleType'ı alır. |
| [GetConceptById](../../aspose.finance.xbrl/xbrlinstance/getconceptbyid)(string) | Belirtilen kimliğe sahip kavramı alır. |
| [GetConceptByLoc](../../aspose.finance.xbrl/xbrlinstance/getconceptbyloc)(Loc) | Konsepti konumlayıcıyla alır. |
| [GetConceptByName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyname)(string) | Belirtilen ada sahip konsepti alır. |
| [GetConceptByUriAndName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyuriandname)(string, string) | Belirtilen uri ve ada sahip kavramı alır. |
| [GetContextById](../../aspose.finance.xbrl/xbrlinstance/getcontextbyid)(string) | Belirtilen id'ye sahip bağlamı alır. |
| [GetPresentationLinks](../../aspose.finance.xbrl/xbrlinstance/getpresentationlinks)(string, string) | xbrl örneğindeki sunum bağlantılarını alır. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getroletypebyuri)(string) | Belirtilen uri'ye sahip RoleType'ı alır. |
| [GetUnitById](../../aspose.finance.xbrl/xbrlinstance/getunitbyid)(string) | Belirtilen kimliğe sahip birimi alır. |
| [IsValid](../../aspose.finance.xbrl/xbrlinstance/isvalid)() | Bu XBRL örneğinin geçerli olup olmadığını kontrol eder. |
| [Validate](../../aspose.finance.xbrl/xbrlinstance/validate)() | Bu XBRL örneğini doğrular. |

### Ayrıca Bakınız

* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- DÜZENLEMEYİN: xmldocmd tarafından oluşturuldu Aspose.Finance.dll için -->
