---
title: "XbrlInstance"
second_title: "Aspose.Finance для .NET справочник API"
description: "XBRL instance — это XML‑фрагмент с корневым элементом, имеющим тег xbrl. XBRL instance содержит факты бизнес‑отчёта, при этом каждый факт соответствует Concept./concept, определённому в их поддерживающем DTS. XBRL instance также содержит контексты и единицы измерения, которые предоставляют дополнительную информацию, необходимую для интерпретации фактов в экземпляре."
type: docs
weight: 8250
url: /ru/net/aspose.finance.xbrl/xbrlinstance/
---
## XbrlInstance class

XBRL instance — это XML‑фрагмент с корневым элементом, имеющим тег xbrl. XBRL instance содержит факты бизнес‑отчёта, при этом каждый факт соответствует [`Concept`](../concept), определённому в их поддерживающем DTS. XBRL instance также содержит контексты и единицы измерения, которые предоставляют дополнительную информацию, необходимую для интерпретации фактов в экземпляре.

```csharp
public class XbrlInstance
```

## Свойства

| Имя | Описание |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl/xbrlinstance/arcrolereferences) { get; set; } | Получает или задаёт коллекцию объектов [`ArcroleReference`](../arcrolereference) в XBRL instance. |
| [Contexts](../../aspose.finance.xbrl/xbrlinstance/contexts) { get; set; } | Получает или задаёт коллекцию объектов [`Context`](../context) в XBRL instance. |
| [Facts](../../aspose.finance.xbrl/xbrlinstance/facts) { get; } | Получает коллекцию объектов [`Fact`](../fact) в XBRL instance. |
| [FootnoteLinks](../../aspose.finance.xbrl/xbrlinstance/footnotelinks) { get; set; } | Получает или задаёт коллекцию объектов [`FootnoteLink`](../footnotelink) в XBRL instance. |
| [Items](../../aspose.finance.xbrl/xbrlinstance/items) { get; } | Получает коллекцию объектов [`Item`](../item) в XBRL instance. |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/xbrlinstance/linkbaserefcollection) { get; } | Получает [`LinkbaseRefCollection`](./linkbaserefcollection) в [`XbrlInstance`](../xbrlinstance). |
| [RoleReferences](../../aspose.finance.xbrl/xbrlinstance/rolereferences) { get; set; } | Получает или задает коллекцию объектов [`RoleReference`](../rolereference) в экземпляре XBRL. |
| [SchemaLocation](../../aspose.finance.xbrl/xbrlinstance/schemalocation) { get; set; } | Получает или задает расположение схемы |
| [SchemaRefs](../../aspose.finance.xbrl/xbrlinstance/schemarefs) { get; } | Получает коллекцию SchemaRef. |
| [Units](../../aspose.finance.xbrl/xbrlinstance/units) { get; set; } | Получает или задает коллекцию объектов [`Unit`](../unit) в экземпляре XBRL. |
| [ValidationErrors](../../aspose.finance.xbrl/xbrlinstance/validationerrors) { get; } | Получает коллекцию ошибок проверки. |
| [XbrlDocument](../../aspose.finance.xbrl/xbrlinstance/xbrldocument) { get; } | Получить [`XbrlDocument`](./xbrldocument), содержащий этот экземпляр. |

## Методы

| Имя | Описание |
| --- | --- |
| [CreateElement](../../aspose.finance.xbrl/xbrlinstance/createelement)(string, string, string) | Создать новый элемент. |
| [GetAllLinkbaseRefCollections](../../aspose.finance.xbrl/xbrlinstance/getalllinkbaserefcollections)() | Получить все коллекции ссылок linkbase в экземпляре XBRL и ссылки на схемы. |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getarcroletypebyuri)(string) | Получает ArcroleType, имеющий указанный uri. |
| [GetConceptById](../../aspose.finance.xbrl/xbrlinstance/getconceptbyid)(string) | Получает концепцию, имеющую указанный идентификатор. |
| [GetConceptByLoc](../../aspose.finance.xbrl/xbrlinstance/getconceptbyloc)(Loc) | Получает концепцию по локатору. |
| [GetConceptByName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyname)(string) | Получает концепцию, имеющую указанное имя. |
| [GetConceptByUriAndName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyuriandname)(string, string) | Получает концепцию, имеющую указанный URI и имя. |
| [GetContextById](../../aspose.finance.xbrl/xbrlinstance/getcontextbyid)(string) | Получает контекст, имеющий указанный id. |
| [GetPresentationLinks](../../aspose.finance.xbrl/xbrlinstance/getpresentationlinks)(string, string) | Получает ссылки презентации в экземпляре XBRL. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getroletypebyuri)(string) | Получает RoleType, имеющий указанный uri. |
| [GetUnitById](../../aspose.finance.xbrl/xbrlinstance/getunitbyid)(string) | Получает единицу, имеющую указанный идентификатор. |
| [IsValid](../../aspose.finance.xbrl/xbrlinstance/isvalid)() | Проверяет, является ли этот экземпляр XBRL действительным. |
| [Validate](../../aspose.finance.xbrl/xbrlinstance/validate)() | Валидирует этот экземпляр XBRL. |

### См. также

* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
