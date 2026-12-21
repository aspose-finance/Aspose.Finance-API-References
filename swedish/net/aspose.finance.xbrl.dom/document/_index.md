---
title: "Dokument"
second_title: "Aspose.Finance för .NET API-referens"
description: "Dokumentet representerar hela inline‑xbrl‑dokumentet. Konceptuellt är det roten i dokumentträdet och ger primär åtkomst till dokumentets data."
type: docs
weight: 6690
url: /sv/net/aspose.finance.xbrl.dom/document/
---
## Document class

Document‑klassen representerar hela det inbäddade xbrl‑dokumentet. Konceptuellt är den roten i dokumentträdet och ger primär åtkomst till dokumentets data.

```csharp
public class Document : Node
```

## Konstruktörer

| Namn | Beskrivning |
| --- | --- |
| [Document](document)() | Standardkonstruktorn. |

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Hämtar den absoluta bas-URI:n för denna nod eller null om implementationen inte kunde erhålla en absolut URI. |
| [CharacterSet](../../aspose.finance.xbrl.dom/document/characterset) { get; } | Hämtar dokumentets kodning. |
| [ChildElements](../../aspose.finance.xbrl.dom/document/childelements) { get; } | Hämtar barn‑elementen. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Hämtar underordnade noder. |
| [ContentType](../../aspose.finance.xbrl.dom/document/contenttype) { get; } | Hämtar dokumentets innehållstyp. |
| [DocumentElement](../../aspose.finance.xbrl.dom/document/documentelement) { get; } | Detta är ett bekvämt attribut som möjliggör direkt åtkomst till barnnoden som är dokumentelementet i dokumentet. |
| [DocumentURI](../../aspose.finance.xbrl.dom/document/documenturi) { get; } | Hämtar dokumentets URI. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Hämtar den första underordnade noden för denna nod. Om det inte finns någon sådan nod returneras null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Hämtar om denna nod har några underordnade. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Hämtar den sista underordnade noden för denna nod. Om det inte finns någon sådan nod returneras null. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Hämtar den lokala delen av det kvalificerade namnet för denna nod. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Hämtar namnrymdens URI för denna nod. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Hämtar noden som omedelbart följer denna nod. Om det inte finns någon sådan nod returneras null. |
| override [NodeName](../../aspose.finance.xbrl.dom/document/nodename) { get; } | Hämtar nodnamnet för dokumentet. |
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

### Se även

* class [Node](../node)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
