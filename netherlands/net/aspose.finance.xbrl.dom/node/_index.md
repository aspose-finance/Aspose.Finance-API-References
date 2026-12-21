---
title: "Node"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "De Node‑klasse is het primaire datatype voor het volledige Document‑objectmodel. Het vertegenwoordigt een enkele node in de documentboom."
type: docs
weight: 7460
url: /nl/net/aspose.finance.xbrl.dom/node/
---
## Node class

De Node‑klasse is het primaire datatype voor het volledige Document‑objectmodel. Het vertegenwoordigt een enkele node in de documentboom.

```csharp
public abstract class Node
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Haalt de absolute basis-URI van dit knooppunt op of null als de implementatie geen absolute URI kon verkrijgen. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Haalt de onderliggende knooppunten op. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Haalt het eerste onderliggende knooppunt van dit knooppunt op. Als zo'n knooppunt niet bestaat, wordt null geretourneerd. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Haalt op of dit knooppunt onderliggende knooppunten heeft. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Haalt het laatste onderliggende knooppunt van dit knooppunt op. Als zo'n knooppunt niet bestaat, wordt null geretourneerd. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Haalt het lokale deel van de gekwalificeerde naam van dit knooppunt op. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Haalt de namespace-URI van dit knooppunt op. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Haalt het knooppunt dat direct volgt op dit knooppunt op. Als zo'n knooppunt niet bestaat, wordt null geretourneerd. |
| abstract [NodeName](../../aspose.finance.xbrl.dom/node/nodename) { get; } | Haalt de knooppuntnaam op, afhankelijk van het type. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Haalt het knooppunttype op. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Haalt op of stelt de waarde van dit knooppunt in, afhankelijk van het type. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Haalt het documentobject op dat aan dit knooppunt is gekoppeld. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Haalt het bovenliggende knooppunt op. |
| virtual [Prefix](../../aspose.finance.xbrl.dom/node/prefix) { get; set; } | Haalt op of stelt het namespace-voorvoegsel van dit knooppunt in. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Haalt het knooppunt op dat direct voorafgaat aan dit knooppunt. Als er geen dergelijk knooppunt bestaat, retourneert dit null. |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | Haalt op of stelt de tekstinhoud van dit knooppunt en zijn afstammelingen in. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Voegt het knooppunt newChild toe aan het einde van de lijst met kinderen van dit knooppunt. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Verwijdert het kindknooppunt aangeduid door old child uit de lijst met kinderen. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Vervangt het kindknooppunt old child door new child in de lijst met kinderen, en retourneert het oude kindknooppunt. |

## Velden

| Naam | Beschrijving |
| --- | --- |
| const [COMMENT_NODE](../../aspose.finance.xbrl.dom/node/comment_node) | Commentaar knooppunttype. |
| const [DOCUMENT_NODE](../../aspose.finance.xbrl.dom/node/document_node) | Document knooppunttype. |
| const [DOCUMENT_TYPE_NODE](../../aspose.finance.xbrl.dom/node/document_type_node) | Documenttype knooppunttype. |
| const [ELEMENT_NODE](../../aspose.finance.xbrl.dom/node/element_node) | Element knooppunttype. |
| const [PROCESSING_INSTRUCTION_NODE](../../aspose.finance.xbrl.dom/node/processing_instruction_node) | Verwerkingsinstructie knooppunttype. |
| const [TEXT_NODE](../../aspose.finance.xbrl.dom/node/text_node) | Tekst knooppunttype. |

### Zie ook

* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
