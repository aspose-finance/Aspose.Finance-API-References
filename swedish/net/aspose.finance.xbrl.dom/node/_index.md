---
title: "Node"
second_title: "Aspose.Finance för .NET API-referens"
description: "Node‑klassen är den primära datatypen för hela Document‑objektmodellen. Den representerar en enskild nod i dokumentträdet."
type: docs
weight: 7460
url: /sv/net/aspose.finance.xbrl.dom/node/
---
## Node class

Node‑klassen är den primära datatypen för hela Document‑objektmodellen. Den representerar en enskild nod i dokumentträdet.

```csharp
public abstract class Node
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Hämtar den absoluta bas-URI:n för denna nod eller null om implementationen inte kunde erhålla en absolut URI. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Hämtar underordnade noder. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Hämtar den första underordnade noden för denna nod. Om det inte finns någon sådan nod returneras null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Hämtar om denna nod har några underordnade. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Hämtar den sista underordnade noden för denna nod. Om det inte finns någon sådan nod returneras null. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Hämtar den lokala delen av det kvalificerade namnet för denna nod. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Hämtar namnrymdens URI för denna nod. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Hämtar noden som omedelbart följer denna nod. Om det inte finns någon sådan nod returneras null. |
| abstract [NodeName](../../aspose.finance.xbrl.dom/node/nodename) { get; } | Hämtar nodens namn, beroende på dess typ. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Hämtar nodtypen. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Hämtar eller anger värdet för denna nod, beroende på dess typ. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Hämtar dokumentobjektet som är associerat med denna nod. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Hämtar föräldranoden. |
| virtual [Prefix](../../aspose.finance.xbrl.dom/node/prefix) { get; set; } | Hämtar eller anger namnrymdsprefixet för denna nod. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Hämtar noden som omedelbart föregår denna nod. Om det inte finns någon sådan nod returneras null. |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | Hämtar eller anger textinnehållet för denna nod och dess undernoder. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Lägger till noden newChild i slutet av listan med barn till denna nod. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Tar bort barnnoden som anges av old child från listan med barn. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Ersätter barnnoden old child med new child i listan med barn och returnerar den gamla barnnoden. |

## Fält

| Namn | Beskrivning |
| --- | --- |
| const [COMMENT_NODE](../../aspose.finance.xbrl.dom/node/comment_node) | Kommentarnodtyp. |
| const [DOCUMENT_NODE](../../aspose.finance.xbrl.dom/node/document_node) | Dokumentnodtyp. |
| const [DOCUMENT_TYPE_NODE](../../aspose.finance.xbrl.dom/node/document_type_node) | Dokumenttypnodtyp. |
| const [ELEMENT_NODE](../../aspose.finance.xbrl.dom/node/element_node) | Elementnodtyp. |
| const [PROCESSING_INSTRUCTION_NODE](../../aspose.finance.xbrl.dom/node/processing_instruction_node) | Processinstruktionsnodtyp. |
| const [TEXT_NODE](../../aspose.finance.xbrl.dom/node/text_node) | Textnodtyp. |

### Se även

* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
