---
title: "ProcessingInstruction"
second_title: "Aspose.Finance для .NET справочник API"
description: "Класс представляет инструкцию обработки, используемую в XML как способ хранить специфичную для процессора информацию в тексте документа."
type: docs
weight: 7480
url: /ru/net/aspose.finance.xbrl.dom/processinginstruction/
---
## ProcessingInstruction class

Класс представляет «инструкцию обработки», используемую в XML как способ сохранять специфичную для процессора информацию в тексте документа.

```csharp
public class ProcessingInstruction : CharacterData
```

## Свойства

| Имя | Описание |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Получает абсолютный базовый URI этого узла или null, если реализация не смогла получить абсолютный URI. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Получает дочерние узлы. |
| [Data](../../aspose.finance.xbrl.dom/characterdata/data) { get; set; } | Получает или задаёт символьные данные узла, реализующего этот интерфейс. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Получает первый дочерний узел этого узла. Если такого узла нет, возвращается null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Определяет, есть ли у этого узла дочерние элементы. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Получает последний дочерний узел этого узла. Если такого узла нет, возвращается null. |
| [Length](../../aspose.finance.xbrl.dom/characterdata/length) { get; } | Получает количество 16‑битных единиц, доступных через data. Это может быть ноль, то есть узлы CharacterData могут быть пустыми. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Получает локальную часть квалифицированного имени этого узла. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Получает URI пространства имён этого узла. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Получает узел, непосредственно следующий за этим узлом. Если такого узла нет, возвращается null. |
| override [NodeName](../../aspose.finance.xbrl.dom/processinginstruction/nodename) { get; } | Получает имя этой инструкции обработки. |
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
| virtual [AppendData](../../aspose.finance.xbrl.dom/characterdata/appenddata)(string) | Добавляет строку в конец символьных данных узла. |
| virtual [DeleteData](../../aspose.finance.xbrl.dom/characterdata/deletedata)(int, int) | Удаляет диапазон содержимого из узла. |
| virtual [InsertData](../../aspose.finance.xbrl.dom/characterdata/insertdata)(int, string) | Вставляет строку в указанном смещении. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Удаляет дочерний узел, указанный как old child, из списка дочерних узлов. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Заменяет дочерний узел old child на new child в списке дочерних узлов и возвращает узел old child. |
| virtual [ReplaceData](../../aspose.finance.xbrl.dom/characterdata/replacedata)(int, int, string) | Заменяет символы, начиная с указанного смещения, указанной строкой. |
| virtual [Substring](../../aspose.finance.xbrl.dom/characterdata/substring)(int, int) | Извлекает диапазон данных из узла. |

### См. также

* class [CharacterData](../characterdata)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
