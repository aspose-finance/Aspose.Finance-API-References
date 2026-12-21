---
title: "HTMLElement"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Alle HTML-elementklassen erven van deze klasse. Elementen die alleen de HTML‑kernattributen blootstellen, worden door deze klasse weergegeven; deze elementen zijn als volgt: SUB SUP SPAN BDOfont TT I B U S STRIKE BIG SMALL phrase EM STRONG DFN CODE SAMP KBD VAR CITE ACRONYM ABBR list DD DTNOFRAMES NOSCRIPTADDRESS CENTERT."
type: docs
weight: 6860
url: /nl/net/aspose.finance.xbrl.dom.html/htmlelement/
---
## HTMLElement class

Alle HTML-elementklassen zijn afgeleid van deze klasse. Elementen die alleen de kernattributen van HTML blootleggen, worden door deze klasse vertegenwoordigd; deze elementen zijn als volgt: speciaal: SUB, SUP, SPAN, BDOfont: TT, I, B, U, S, STRIKE, BIG, SMALL frase: EM, STRONG, DFN, CODE, SAMP, KBD, VAR, CITE, ACRONYM, ABBR lijst: DD, DTNOFRAMES, NOSCRIPTADDRESS, CENTERT.

```csharp
public class HTMLElement : Element
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Attributes](../../aspose.finance.xbrl.dom/element/attributes) { get; } | Haalt de attributen van het element op. |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Haalt de absolute basis-URI van dit knooppunt op of null als de implementatie geen absolute URI kon verkrijgen. |
| [ChildElements](../../aspose.finance.xbrl.dom/element/childelements) { get; } | Haalt de onderliggende elementen van het element op. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Haalt de onderliggende knooppunten op. |
| [ClassName](../../aspose.finance.xbrl.dom.html/htmlelement/classname) { get; set; } | Haalt op of stelt het class-attribuut van het element in. Dit attribuut is hernoemd vanwege conflicten met het sleutelwoord "class" dat door veel talen wordt gebruikt. Zie de definitie van het class-attribuut in HTML 4.01. |
| [Dir](../../aspose.finance.xbrl.dom.html/htmlelement/dir) { get; set; } | Haalt op of stelt de basisrichting van directioneel neutrale tekst en de richting van tabellen in. Zie de definitie van het dir-attribuut in HTML 4.01. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Haalt het eerste onderliggende knooppunt van dit knooppunt op. Als zo'n knooppunt niet bestaat, wordt null geretourneerd. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Haalt op of dit knooppunt onderliggende knooppunten heeft. |
| [Id](../../aspose.finance.xbrl.dom.html/htmlelement/id) { get; set; } | Haalt op of stelt de identifier van het element in. Zie de definitie van het id-attribuut in HTML 4.01. |
| [Lang](../../aspose.finance.xbrl.dom.html/htmlelement/lang) { get; set; } | Haalt op of stelt de taalcode gedefinieerd in RFC 1766 in. Zie de definitie van het lang-attribuut in HTML 4.01. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Haalt het laatste onderliggende knooppunt van dit knooppunt op. Als zo'n knooppunt niet bestaat, wordt null geretourneerd. |
| override [LocalName](../../aspose.finance.xbrl.dom/element/localname) { get; } | Haalt de lokale naam van het element op. |
| override [NamespaceURI](../../aspose.finance.xbrl.dom/element/namespaceuri) { get; } | Haalt de namespace-URI van het element op. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Haalt het knooppunt dat direct volgt op dit knooppunt op. Als zo'n knooppunt niet bestaat, wordt null geretourneerd. |
| override [NodeName](../../aspose.finance.xbrl.dom/element/nodename) { get; } | Haalt de knooppuntnaam van het element op. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Haalt het knooppunttype op. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Haalt op of stelt de waarde van dit knooppunt in, afhankelijk van het type. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Haalt het documentobject op dat aan dit knooppunt is gekoppeld. |
| [ParentElement](../../aspose.finance.xbrl.dom/element/parentelement) { get; } | Haalt het bovenliggende element van het element op. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Haalt het bovenliggende knooppunt op. |
| override [Prefix](../../aspose.finance.xbrl.dom/element/prefix) { get; } | Haalt het voorvoegsel van het element op. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Haalt het knooppunt op dat direct voorafgaat aan dit knooppunt. Als er geen dergelijk knooppunt bestaat, retourneert dit null. |
| override [TextContent](../../aspose.finance.xbrl.dom/element/textcontent) { get; set; } | Haalt de tekstinhoud van het element op. |
| [Title](../../aspose.finance.xbrl.dom.html/htmlelement/title) { get; set; } | Haalt op of stelt de adviserende titel van het element in. Zie de definitie van het title-attribuut in HTML 4.01. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Voegt het knooppunt newChild toe aan het einde van de lijst met kinderen van dit knooppunt. |
| [GetAttribute](../../aspose.finance.xbrl.dom/element/getattribute)(string) | Haalt een attribuutwaarde op op basis van de naam. |
| [GetAttributeNS](../../aspose.finance.xbrl.dom/element/getattributens)(string, string) | Haalt een attribuutwaarde op op basis van de lokale naam en namespace-URI. |
| [HasAttribute](../../aspose.finance.xbrl.dom/element/hasattribute)(string) | Retourneert true wanneer een attribuut met een opgegeven naam is gespecificeerd op dit element of een standaardwaarde heeft, anders false. |
| [HasAttributeNS](../../aspose.finance.xbrl.dom/element/hasattributens)(string, string) | Retourneert true wanneer een attribuut met een opgegeven lokale naam en namespace-URI is gespecificeerd op dit element of een standaardwaarde heeft, anders false. |
| [RemoveAttribute](../../aspose.finance.xbrl.dom/element/removeattribute)(string) | Verwijdert een attribuut op basis van de naam. |
| [RemoveAttributeNS](../../aspose.finance.xbrl.dom/element/removeattributens)(string, string) | Verwijdert een attribuut op basis van de lokale naam en namespace-URI. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Verwijdert het kindknooppunt aangeduid door old child uit de lijst met kinderen. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Vervangt het kindknooppunt old child door new child in de lijst met kinderen, en retourneert het oude kindknooppunt. |
| [SetAttribute](../../aspose.finance.xbrl.dom/element/setattribute)(string, string) | Voegt een nieuw attribuut toe. Als er al een attribuut met die naam aanwezig is in het element, wordt de waarde gewijzigd in de waarde van de value‑parameter. |
| [SetAttributeNS](../../aspose.finance.xbrl.dom/element/setattributens)(string, string, string) | Voegt een nieuw attribuut toe. Als er al een attribuut met dezelfde lokale naam en namespace-URI aanwezig is op het element, wordt het voorvoegsel gewijzigd in het voorvoegsel van de qualifiedName, en wordt de waarde gewijzigd in de value‑parameter. |

### Zie ook

* class [Element](../../aspose.finance.xbrl.dom/element)
* namespace [Aspose.Finance.Xbrl.Dom.Html](../../aspose.finance.xbrl.dom.html)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
