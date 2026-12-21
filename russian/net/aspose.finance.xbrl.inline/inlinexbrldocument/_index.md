---
title: "InlineXbrlDocument"
second_title: "Aspose.Finance для .NET справочник API"
description: "Встроенный документ XBRL."
type: docs
weight: 7790
url: /ru/net/aspose.finance.xbrl.inline/inlinexbrldocument/
---
## InlineXbrlDocument class

Встроенный документ XBRL.

```csharp
public class InlineXbrlDocument : Document
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [InlineXbrlDocument](inlinexbrldocument#constructor)(string) | Инициализирует новый экземпляр класса [`InlineXbrlDocument`](../inlinexbrldocument) и открывает файл. |
| [InlineXbrlDocument](inlinexbrldocument#constructor_1)(string, LoadOptions) | Инициализирует новый экземпляр класса [`InlineXbrlDocument`](../inlinexbrldocument) и открывает файл. |

## Свойства

| Имя | Описание |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl.inline/inlinexbrldocument/arcrolereferences) { get; } | Получает коллекцию [`ArcroleReference`](../../aspose.finance.xbrl/arcrolereference) в inline XBRL документе. |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Получает абсолютный базовый URI этого узла или null, если реализация не смогла получить абсолютный URI. |
| [CharacterSet](../../aspose.finance.xbrl.dom/document/characterset) { get; } | Получает кодировку документа. |
| [ChildElements](../../aspose.finance.xbrl.dom/document/childelements) { get; } | Получает дочерние элементы. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Получает дочерние узлы. |
| [ContentType](../../aspose.finance.xbrl.dom/document/contenttype) { get; } | Получает тип содержимого документа. |
| [Contexts](../../aspose.finance.xbrl.inline/inlinexbrldocument/contexts) { get; } | Получает коллекцию [`Context`](../../aspose.finance.xbrl/context) в inline XBRL документе. |
| [Continuations](../../aspose.finance.xbrl.inline/inlinexbrldocument/continuations) { get; } | Получает коллекцию [`InlineContinuation`](../inlinecontinuation) в inline XBRL документе. |
| [DocumentElement](../../aspose.finance.xbrl.dom/document/documentelement) { get; } | Это удобный атрибут, который позволяет прямой доступ к дочернему узлу, являющемуся элементом документа. |
| [DocumentURI](../../aspose.finance.xbrl.dom/document/documenturi) { get; } | Получает URI документа. |
| [Facts](../../aspose.finance.xbrl.inline/inlinexbrldocument/facts) { get; } | Получает коллекцию [`InlineFact`](../inlinefact) в inline XBRL документе. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Получает первый дочерний узел этого узла. Если такого узла нет, возвращается null. |
| [Footnotes](../../aspose.finance.xbrl.inline/inlinexbrldocument/footnotes) { get; } | Получает коллекцию [`InlineFootnote`](../inlinefootnote) в inline XBRL документе. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Определяет, есть ли у этого узла дочерние элементы. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Получает последний дочерний узел этого узла. Если такого узла нет, возвращается null. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Получает локальную часть квалифицированного имени этого узла. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Получает URI пространства имён этого узла. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Получает узел, непосредственно следующий за этим узлом. Если такого узла нет, возвращается null. |
| override [NodeName](../../aspose.finance.xbrl.dom/document/nodename) { get; } | Получает имя узла документа. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Получает тип узла. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Получает или задает значение этого узла в зависимости от его типа. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Получает объект документа, связанный с этим узлом. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Получает родительский узел. |
| virtual [Prefix](../../aspose.finance.xbrl.dom/node/prefix) { get; set; } | Получает или задаёт префикс пространства имён этого узла. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Получает узел, непосредственно предшествующий этому узлу. Если такого узла нет, возвращает null. |
| [References](../../aspose.finance.xbrl.inline/inlinexbrldocument/references) { get; } | Получает [`InlineReferences`](../inlinereferences) в inline XBRL документе. |
| [Relationships](../../aspose.finance.xbrl.inline/inlinexbrldocument/relationships) { get; } | Получает коллекцию [`InlineRelationship`](../inlinerelationship) в inline XBRL документе. |
| [RoleReferences](../../aspose.finance.xbrl.inline/inlinexbrldocument/rolereferences) { get; } | Получает коллекцию [`RoleReference`](../../aspose.finance.xbrl/rolereference) в inline XBRL документе. |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | Получает или задаёт текстовое содержимое этого узла и его потомков. |
| [Units](../../aspose.finance.xbrl.inline/inlinexbrldocument/units) { get; } | Получает коллекцию [`Unit`](../../aspose.finance.xbrl/unit) в inline XBRL документе. |
| [ValidationErrors](../../aspose.finance.xbrl.inline/inlinexbrldocument/validationerrors) { get; set; } | Получает коллекцию [`ValidationError`](../../aspose.finance.xbrl.validator/validationerror) в inline XBRL документе. |

## Методы

| Имя | Описание |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Добавляет узел newChild в конец списка дочерних узлов этого узла. |
| [CreateHtmlElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createhtmlelement)(string, string) | Создает элемент Html. |
| [CreateInlineXbrlElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createinlinexbrlelement)(string, string) | Создает элемент inline xbrl. |
| [CreateXbrlInstanceElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createxbrlinstanceelement)(string, string) | Создает элемент экземпляра xbrl. |
| [CreateXbrlLinkbaseElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createxbrllinkbaseelement)(string, string) | Создает элемент xbrl linkbase. |
| [ExportToXbrl](../../aspose.finance.xbrl.inline/inlinexbrldocument/exporttoxbrl#exporttoxbrl)() | Экспортирует в объект XbrlDocument. |
| [ExportToXbrl](../../aspose.finance.xbrl.inline/inlinexbrldocument/exporttoxbrl#exporttoxbrl_1)(Stream) | Экспортирует в поток xbrl. |
| [ExportToXbrl](../../aspose.finance.xbrl.inline/inlinexbrldocument/exporttoxbrl#exporttoxbrl_2)(string) | Экспортирует в файл xbrl. |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl.inline/inlinexbrldocument/getarcroletypebyuri)(string) | Получает ArcroleType, имеющий указанный uri. |
| [GetConceptById](../../aspose.finance.xbrl.inline/inlinexbrldocument/getconceptbyid)(string) | Получает контекст, имеющий указанный id. |
| [GetConceptByLoc](../../aspose.finance.xbrl.inline/inlinexbrldocument/getconceptbyloc)(Loc) | Получает концепцию по локатору. |
| [GetConceptByName](../../aspose.finance.xbrl.inline/inlinexbrldocument/getconceptbyname)(string) | Получает концепцию, имеющую указанное имя. |
| [GetContextById](../../aspose.finance.xbrl.inline/inlinexbrldocument/getcontextbyid)(string) | Получает контекст, имеющий указанный id. |
| [GetContinuationChainByContinuationReference](../../aspose.finance.xbrl.inline/inlinexbrldocument/getcontinuationchainbycontinuationreference)(string) | Получает цепочку продолжения согласно ссылке на продолжение. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl.inline/inlinexbrldocument/getroletypebyuri)(string) | Получает RoleType, имеющий указанный uri. |
| [GetUnitById](../../aspose.finance.xbrl.inline/inlinexbrldocument/getunitbyid)(string) | Получает единицу, имеющую указанный идентификатор. |
| [IsValid](../../aspose.finance.xbrl.inline/inlinexbrldocument/isvalid)() | Проверяет, является ли этот inlince XBRL документ действительным. |
| [RefreshInlineXbrlObjects](../../aspose.finance.xbrl.inline/inlinexbrldocument/refreshinlinexbrlobjects)() | Если добавить, обновить или удалить элементы Inline Xbrl в дереве DOM, этот метод следует вызвать для обновления объектов inline xbrl. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Удаляет дочерний узел, указанный как old child, из списка дочерних узлов. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Заменяет дочерний узел old child на new child в списке дочерних узлов и возвращает узел old child. |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save)(Stream) | Создаёт и сохраняет файл inline xbrl в поток. |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save_2)(string) | Создаёт и сохраняет файл inline xbrl на диск. |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save_1)(Stream, SaveOptions) | Создаёт и сохраняет файл inline xbrl в поток. |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save_3)(string, SaveOptions) | Создаёт и сохраняет файл inline xbrl на диск. |
| [Validate](../../aspose.finance.xbrl.inline/inlinexbrldocument/validate)() | Проверяет корректность этого inline XBRL документа. |

### См. также

* class [Document](../../aspose.finance.xbrl.dom/document)
* namespace [Aspose.Finance.Xbrl.Inline](../../aspose.finance.xbrl.inline)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
