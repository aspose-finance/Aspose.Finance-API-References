---
title: "Document"
second_title: "Aspose.Finance для .NET справочник API"
description: "Документ представляет собой весь встроенный xbrl‑документ. Концептуально он является корнем дерева документа и обеспечивает основной доступ к данным документа."
type: docs
weight: 6690
url: /ru/net/aspose.finance.xbrl.dom/document/
---
## Document class

Класс Document представляет весь встроенный документ xbrl. Концептуально он является корнем дерева документа и обеспечивает основной доступ к данным документа.

```csharp
public class Document : Node
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Document](document)() | Конструктор по умолчанию. |

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Получает абсолютный базовый URI этого узла или null, если реализация не смогла получить абсолютный URI. |
| [CharacterSet](../../aspose.finance.xbrl.dom/document/characterset) { get; } | Получает кодировку документа. |
| [ChildElements](../../aspose.finance.xbrl.dom/document/childelements) { get; } | Получает дочерние элементы. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Получает дочерние узлы. |
| [ContentType](../../aspose.finance.xbrl.dom/document/contenttype) { get; } | Получает тип содержимого документа. |
| [DocumentElement](../../aspose.finance.xbrl.dom/document/documentelement) { get; } | Это удобный атрибут, который позволяет прямой доступ к дочернему узлу, являющемуся элементом документа. |
| [DocumentURI](../../aspose.finance.xbrl.dom/document/documenturi) { get; } | Получает URI документа. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Получает первый дочерний узел этого узла. Если такого узла нет, возвращается null. |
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
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | Получает или задаёт текстовое содержимое этого узла и его потомков. |

## Методы

| Имя | Описание |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Добавляет узел newChild в конец списка дочерних узлов этого узла. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Удаляет дочерний узел, указанный как old child, из списка дочерних узлов. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Заменяет дочерний узел old child на new child в списке дочерних узлов и возвращает узел old child. |

### См. также

* class [Node](../node)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
