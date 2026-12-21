---
title: "HTMLElement"
second_title: "Aspose.Finance för .NET API-referens"
description: "Alla HTML-elementklasser ärver från denna klass. Element som endast exponerar HTML:s grundattribut representeras av denna klass; dessa element är följande special SUB SUP SPAN BDOfont TT I B U S STRIKE BIG SMALL phrase EM STRONG DFN CODE SAMP KBD VAR CITE ACRONYM ABBR list DD DTNOFRAMES NOSCRIPTADDRESS CENTERT."
type: docs
weight: 6860
url: /sv/net/aspose.finance.xbrl.dom.html/htmlelement/
---
## HTMLElement class

Alla HTML-elementklasser ärver från denna klass. Element som endast exponerar HTML:s kärnattribut representeras av denna klass, dessa element är följande: special: SUB, SUP, SPAN, BDOfont: TT, I, B, U, S, STRIKE, BIG, SMALL phrase: EM, STRONG, DFN, CODE, SAMP, KBD, VAR, CITE, ACRONYM, ABBR list: DD, DTNOFRAMES, NOSCRIPTADDRESS, CENTERT.

```csharp
public class HTMLElement : Element
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [Attributes](../../aspose.finance.xbrl.dom/element/attributes) { get; } | Hämtar elementets attribut. |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Hämtar den absoluta bas-URI:n för denna nod eller null om implementationen inte kunde erhålla en absolut URI. |
| [ChildElements](../../aspose.finance.xbrl.dom/element/childelements) { get; } | Hämtar elementets underordnade element. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Hämtar underordnade noder. |
| [ClassName](../../aspose.finance.xbrl.dom.html/htmlelement/classname) { get; set; } | Hämtar eller anger klassattributen för elementet. Detta attribut har bytts namn på grund av konflikter med nyckelordet "class" som exponeras av många språk. Se definitionen av klassattributet i HTML 4.01. |
| [Dir](../../aspose.finance.xbrl.dom.html/htmlelement/dir) { get; set; } | Hämtar eller anger basriktningen för riktningneutral text och tabellers riktning. Se definitionen av dir-attributet i HTML 4.01. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Hämtar den första underordnade noden för denna nod. Om det inte finns någon sådan nod returneras null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Hämtar om denna nod har några underordnade. |
| [Id](../../aspose.finance.xbrl.dom.html/htmlelement/id) { get; set; } | Hämtar eller anger elementets identifierare. Se definitionen av id-attributet i HTML 4.01. |
| [Lang](../../aspose.finance.xbrl.dom.html/htmlelement/lang) { get; set; } | Hämtar eller anger språkkoden definierad i RFC 1766. Se definitionen av lang-attributet i HTML 4.01. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Hämtar den sista underordnade noden för denna nod. Om det inte finns någon sådan nod returneras null. |
| override [LocalName](../../aspose.finance.xbrl.dom/element/localname) { get; } | Hämtar det lokala namnet på elementet. |
| override [NamespaceURI](../../aspose.finance.xbrl.dom/element/namespaceuri) { get; } | Hämtar namnrymdens URI för elementet. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Hämtar noden som omedelbart följer denna nod. Om det inte finns någon sådan nod returneras null. |
| override [NodeName](../../aspose.finance.xbrl.dom/element/nodename) { get; } | Hämtar nodnamnet för elementet. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Hämtar nodtypen. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Hämtar eller anger värdet för denna nod, beroende på dess typ. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Hämtar dokumentobjektet som är associerat med denna nod. |
| [ParentElement](../../aspose.finance.xbrl.dom/element/parentelement) { get; } | Hämtar förälderelementet för elementet. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Hämtar föräldranoden. |
| override [Prefix](../../aspose.finance.xbrl.dom/element/prefix) { get; } | Hämtar elementets prefix. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Hämtar noden som omedelbart föregår denna nod. Om det inte finns någon sådan nod returneras null. |
| override [TextContent](../../aspose.finance.xbrl.dom/element/textcontent) { get; set; } | Hämtar elementets textinnehåll. |
| [Title](../../aspose.finance.xbrl.dom.html/htmlelement/title) { get; set; } | Hämtar eller anger elementets rådgivande titel. Se definitionen av title-attributet i HTML 4.01. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Lägger till noden newChild i slutet av listan med barn till denna nod. |
| [GetAttribute](../../aspose.finance.xbrl.dom/element/getattribute)(string) | Hämtar ett attributvärde efter namn. |
| [GetAttributeNS](../../aspose.finance.xbrl.dom/element/getattributens)(string, string) | Hämtar ett attributvärde efter lokalt namn och namnrymds-URI. |
| [HasAttribute](../../aspose.finance.xbrl.dom/element/hasattribute)(string) | Returnerar true när ett attribut med ett givet namn är specificerat på detta element eller har ett standardvärde, annars false. |
| [HasAttributeNS](../../aspose.finance.xbrl.dom/element/hasattributens)(string, string) | Returnerar true när ett attribut med ett givet lokalt namn och namnrymds-URI är specificerat på detta element eller har ett standardvärde, annars false. |
| [RemoveAttribute](../../aspose.finance.xbrl.dom/element/removeattribute)(string) | Tar bort ett attribut efter namn. |
| [RemoveAttributeNS](../../aspose.finance.xbrl.dom/element/removeattributens)(string, string) | Tar bort ett attribut efter lokalt namn och namnrymds-URI. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Tar bort barnnoden som anges av old child från listan med barn. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Ersätter barnnoden old child med new child i listan med barn och returnerar den gamla barnnoden. |
| [SetAttribute](../../aspose.finance.xbrl.dom/element/setattribute)(string, string) | Lägger till ett nytt attribut. Om ett attribut med det namnet redan finns i elementet ändras dess värde till värdet för parametern value. |
| [SetAttributeNS](../../aspose.finance.xbrl.dom/element/setattributens)(string, string, string) | Lägger till ett nytt attribut. Om ett attribut med samma lokala namn och namnrymds-URI redan finns på elementet ändras dess prefix till prefixdelen av qualifiedName, och dess värde ändras till värdeparametern. |

### Se även

* class [Element](../../aspose.finance.xbrl.dom/element)
* namespace [Aspose.Finance.Xbrl.Dom.Html](../../aspose.finance.xbrl.dom.html)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
