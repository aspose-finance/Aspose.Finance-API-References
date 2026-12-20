---
title: "XbrlInstance"
second_title: "مرجع API لـ Aspose.Finance لـ .NET"
description: "مثيل XBRL هو جزء XML مع عنصر جذري يحمل علامة xbrl. يحتوي مثيل XBRL على حقائق تقرير الأعمال، حيث يتطابق كل حقيقة مع Concept./concept معرف في نظام DTS الداعم لها. كما يحتوي مثيل XBRL على سياقات ووحدات توفر معلومات إضافية ضرورية لتفسير الحقائق في المثيل."
type: docs
weight: 8250
url: /ar/net/aspose.finance.xbrl/xbrlinstance/
---
## XbrlInstance class

مثيل XBRL هو جزء XML مع عنصر جذري يحمل علامة xbrl. يحتوي مثيل XBRL على حقائق تقرير الأعمال، حيث يتطابق كل حقيقة مع [`Concept`](../concept) معرف في نظام DTS الداعم لها. كما يحتوي مثيل XBRL على سياقات ووحدات توفر معلومات إضافية ضرورية لتفسير الحقائق في المثيل.

```csharp
public class XbrlInstance
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl/xbrlinstance/arcrolereferences) { get; set; } | الحصول على أو تعيين مجموعة كائنات [`ArcroleReference`](../arcrolereference) في مثيل XBRL. |
| [Contexts](../../aspose.finance.xbrl/xbrlinstance/contexts) { get; set; } | يحصل أو يضبط مجموعة كائنات [`Context`](../context) في نسخة XBRL. |
| [Facts](../../aspose.finance.xbrl/xbrlinstance/facts) { get; } | يحصل على مجموعة كائنات [`Fact`](../fact) في نسخة XBRL. |
| [FootnoteLinks](../../aspose.finance.xbrl/xbrlinstance/footnotelinks) { get; set; } | يحصل أو يضبط مجموعة كائنات [`FootnoteLink`](../footnotelink) في نسخة XBRL. |
| [Items](../../aspose.finance.xbrl/xbrlinstance/items) { get; } | يحصل على مجموعة كائنات [`Item`](../item) في نسخة XBRL. |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/xbrlinstance/linkbaserefcollection) { get; } | يحصل على [`LinkbaseRefCollection`](./linkbaserefcollection) في [`XbrlInstance`](../xbrlinstance). |
| [RoleReferences](../../aspose.finance.xbrl/xbrlinstance/rolereferences) { get; set; } | يحصل أو يضبط مجموعة كائنات [`RoleReference`](../rolereference) في نسخة XBRL. |
| [SchemaLocation](../../aspose.finance.xbrl/xbrlinstance/schemalocation) { get; set; } | يحصل أو يضبط موقع المخطط |
| [SchemaRefs](../../aspose.finance.xbrl/xbrlinstance/schemarefs) { get; } | يحصل على مجموعة SchemaRef. |
| [Units](../../aspose.finance.xbrl/xbrlinstance/units) { get; set; } | يحصل أو يضبط مجموعة كائنات [`Unit`](../unit) في نسخة XBRL. |
| [ValidationErrors](../../aspose.finance.xbrl/xbrlinstance/validationerrors) { get; } | يحصل على مجموعة أخطاء التحقق. |
| [XbrlDocument](../../aspose.finance.xbrl/xbrlinstance/xbrldocument) { get; } | احصل على [`XbrlDocument`](./xbrldocument) الذي يحتوي على هذه النسخة. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [CreateElement](../../aspose.finance.xbrl/xbrlinstance/createelement)(string, string, string) | إنشاء عنصر جديد. |
| [GetAllLinkbaseRefCollections](../../aspose.finance.xbrl/xbrlinstance/getalllinkbaserefcollections)() | احصل على جميع مجموعات مراجع linkbase في نسخة XBRL ومراجع المخطط. |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getarcroletypebyuri)(string) | يحصل على ArcroleType الذي لديه uri المحدد. |
| [GetConceptById](../../aspose.finance.xbrl/xbrlinstance/getconceptbyid)(string) | يحصل على المفهوم الذي له المعرف المحدد. |
| [GetConceptByLoc](../../aspose.finance.xbrl/xbrlinstance/getconceptbyloc)(Loc) | يحصل على المفهوم بواسطة المحدد. |
| [GetConceptByName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyname)(string) | يحصل على المفهوم الذي لديه الاسم المحدد. |
| [GetConceptByUriAndName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyuriandname)(string, string) | يحصل على المفهوم الذي له الـ uri والاسم المحددين. |
| [GetContextById](../../aspose.finance.xbrl/xbrlinstance/getcontextbyid)(string) | يحصل على السياق الذي لديه المعرف المحدد. |
| [GetPresentationLinks](../../aspose.finance.xbrl/xbrlinstance/getpresentationlinks)(string, string) | يحصل على روابط العرض في نسخة XBRL. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getroletypebyuri)(string) | يحصل على RoleType الذي لديه uri المحدد. |
| [GetUnitById](../../aspose.finance.xbrl/xbrlinstance/getunitbyid)(string) | يحصل على الوحدة التي لديها المعرف المحدد. |
| [IsValid](../../aspose.finance.xbrl/xbrlinstance/isvalid)() | يتحقق مما إذا كانت نسخة XBRL هذه صالحة. |
| [Validate](../../aspose.finance.xbrl/xbrlinstance/validate)() | يتحقق من صحة نسخة XBRL هذه. |

### انظر أيضًا

* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- لا تقم بالتعديل: تم الإنشاء بواسطة xmldocmd لـ Aspose.Finance.dll -->
