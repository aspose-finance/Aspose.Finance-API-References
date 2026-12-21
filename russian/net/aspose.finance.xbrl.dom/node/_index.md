---
title: "Node"
second_title: "Aspose.Finance для .NET справочник API"
description: "Класс Node является основным типом данных для всей модели объектов Document. Он представляет отдельный узел в дереве документа."
type: docs
weight: 7460
url: /ru/net/aspose.finance.xbrl.dom/node/
---
## Node class

Класс Node является основным типом данных для всей модели объектов Document. Он представляет отдельный узел в дереве документа.

```csharp
public abstract class Node
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Получает абсолютный базовый URI этого узла или null, если реализация не смогла получить абсолютный URI. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Получает дочерние узлы. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Получает первый дочерний узел этого узла. Если такого узла нет, возвращается null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Определяет, есть ли у этого узла дочерние элементы. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Получает последний дочерний узел этого узла. Если такого узла нет, возвращается null. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Получает локальную часть квалифицированного имени этого узла. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Получает URI пространства имён этого узла. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Получает узел, непосредственно следующий за этим узлом. Если такого узла нет, возвращается null. |
| abstract [NodeName](../../aspose.finance.xbrl.dom/node/nodename) { get; } | Получает имя узла в зависимости от его типа. |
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

## Fields

| Имя | Описание |
| --- | --- |
| const [COMMENT_NODE](../../aspose.finance.xbrl.dom/node/comment_node) | Тип узла комментария. |
| const [DOCUMENT_NODE](../../aspose.finance.xbrl.dom/node/document_node) | Тип узла документа. |
| const [DOCUMENT_TYPE_NODE](../../aspose.finance.xbrl.dom/node/document_type_node) | Тип узла типа документа. |
| const [ELEMENT_NODE](../../aspose.finance.xbrl.dom/node/element_node) | Тип узла элемента. |
| const [PROCESSING_INSTRUCTION_NODE](../../aspose.finance.xbrl.dom/node/processing_instruction_node) | Тип узла инструкции обработки. |
| const [TEXT_NODE](../../aspose.finance.xbrl.dom/node/text_node) | Тип узла текста. |

### См. также

* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
