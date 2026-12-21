---
title: "ProcessingInstruction"
second_title: "Aspose.Finance för .NET API-referens"
description: "Klassen representerar en processinstruktion som används i XML för att behålla processor-specifik information i dokumentets text."
type: docs
weight: 7480
url: /sv/net/aspose.finance.xbrl.dom/processinginstruction/
---
## ProcessingInstruction class

Klassen representerar en \"processinstruktion\", som används i XML för att behålla processor‑specifik information i dokumentets text.

```csharp
public class ProcessingInstruction : CharacterData
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Hämtar den absoluta bas-URI:n för denna nod eller null om implementationen inte kunde erhålla en absolut URI. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Hämtar underordnade noder. |
| [Data](../../aspose.finance.xbrl.dom/characterdata/data) { get; set; } | Hämtar eller anger teckendatan för noden som implementerar detta gränssnitt. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Hämtar den första underordnade noden för denna nod. Om det inte finns någon sådan nod returneras null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Hämtar om denna nod har några underordnade. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Hämtar den sista underordnade noden för denna nod. Om det inte finns någon sådan nod returneras null. |
| [Length](../../aspose.finance.xbrl.dom/characterdata/length) { get; } | Hämtar antalet 16-bitarsenheter som är tillgängliga via data. Detta kan ha värdet noll, d.v.s. kan CharacterData-noder vara tomma. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Hämtar den lokala delen av det kvalificerade namnet för denna nod. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Hämtar namnrymdens URI för denna nod. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Hämtar noden som omedelbart följer denna nod. Om det inte finns någon sådan nod returneras null. |
| override [NodeName](../../aspose.finance.xbrl.dom/processinginstruction/nodename) { get; } | Hämtar namnet på denna processinstruktion. |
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
| virtual [AppendData](../../aspose.finance.xbrl.dom/characterdata/appenddata)(string) | Lägger till strängen i slutet av nodens teckendata. |
| virtual [DeleteData](../../aspose.finance.xbrl.dom/characterdata/deletedata)(int, int) | Tar bort ett område av innehåll från noden. |
| virtual [InsertData](../../aspose.finance.xbrl.dom/characterdata/insertdata)(int, string) | Infogar en sträng på den angivna förskjutningen. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Tar bort barnnoden som anges av old child från listan med barn. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Ersätter barnnoden old child med new child i listan med barn och returnerar den gamla barnnoden. |
| virtual [ReplaceData](../../aspose.finance.xbrl.dom/characterdata/replacedata)(int, int, string) | Ersätter tecknen som börjar vid den angivna förskjutningen med den angivna strängen. |
| virtual [Substring](../../aspose.finance.xbrl.dom/characterdata/substring)(int, int) | Extraherar ett område av data från noden. |

### Se även

* class [CharacterData](../characterdata)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
