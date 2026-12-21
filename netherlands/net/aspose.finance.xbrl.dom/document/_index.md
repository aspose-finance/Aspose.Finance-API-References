---
title: "Document"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Het Document vertegenwoordigt het volledige inline xbrl‑document. Conceptueel is het de wortel van de documentboom en biedt het primaire toegang tot de gegevens van het document."
type: docs
weight: 6690
url: /nl/net/aspose.finance.xbrl.dom/document/
---
## Document class

Het Document vertegenwoordigt het volledige inline‑xbrl‑document. Conceptueel is het de wortel van de documentboom en biedt het primaire toegang tot de gegevens van het document.

```csharp
public class Document : Node
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Document](document)() | De standaardconstructor. |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Haalt de absolute basis-URI van dit knooppunt op of null als de implementatie geen absolute URI kon verkrijgen. |
| [CharacterSet](../../aspose.finance.xbrl.dom/document/characterset) { get; } | Haalt de codering van het document op. |
| [ChildElements](../../aspose.finance.xbrl.dom/document/childelements) { get; } | Haalt de onderliggende elementen op. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Haalt de onderliggende knooppunten op. |
| [ContentType](../../aspose.finance.xbrl.dom/document/contenttype) { get; } | Haalt het inhoudstype van het document op. |
| [DocumentElement](../../aspose.finance.xbrl.dom/document/documentelement) { get; } | Dit is een handig attribuut dat directe toegang biedt tot het onderliggende knooppunt dat het documentelement van het document is. |
| [DocumentURI](../../aspose.finance.xbrl.dom/document/documenturi) { get; } | Haalt de URI van het document op. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Haalt het eerste onderliggende knooppunt van dit knooppunt op. Als zo'n knooppunt niet bestaat, wordt null geretourneerd. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Haalt op of dit knooppunt onderliggende knooppunten heeft. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Haalt het laatste onderliggende knooppunt van dit knooppunt op. Als zo'n knooppunt niet bestaat, wordt null geretourneerd. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Haalt het lokale deel van de gekwalificeerde naam van dit knooppunt op. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Haalt de namespace-URI van dit knooppunt op. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Haalt het knooppunt dat direct volgt op dit knooppunt op. Als zo'n knooppunt niet bestaat, wordt null geretourneerd. |
| override [NodeName](../../aspose.finance.xbrl.dom/document/nodename) { get; } | Haalt de knooppuntnaam van het document op. |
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

### Zie ook

* class [Node](../node)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
