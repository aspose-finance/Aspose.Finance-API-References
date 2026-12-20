---
title: "HTMLElement"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Alle HTML-Elementklassen erben von dieser Klasse. Elemente, die nur die HTML-Grundeigenschaften bereitstellen, werden durch diese Klasse repräsentiert; diese Elemente sind wie folgt special SUB SUP SPAN BDOfont TT I B U S STRIKE BIG SMALL phrase EM STRONG DFN CODE SAMP KBD VAR CITE ACRONYM ABBR list DD DTNOFRAMES NOSCRIPTADDRESS CENTERT."
type: docs
weight: 6860
url: /de/net/aspose.finance.xbrl.dom.html/htmlelement/
---
## HTMLElement class

Alle HTML-Elementklassen leiten sich von dieser Klasse ab. Elemente, die nur die Kernattribute von HTML bereitstellen, werden durch diese Klasse repräsentiert; diese Elemente sind wie folgt: special: SUB, SUP, SPAN, BDOfont: TT, I, B, U, S, STRIKE, BIG, SMALL phrase: EM, STRONG, DFN, CODE, SAMP, KBD, VAR, CITE, ACRONYM, ABBR list: DD, DTNOFRAMES, NOSCRIPTADDRESS, CENTERT.

```csharp
public class HTMLElement : Element
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Attributes](../../aspose.finance.xbrl.dom/element/attributes) { get; } | Liest die Attribute des Elements. |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Liest die absolute Basis-URI dieses Knotens oder null, wenn die Implementierung keine absolute URI ermitteln konnte. |
| [ChildElements](../../aspose.finance.xbrl.dom/element/childelements) { get; } | Liest die Kindelemente des Elements. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Liest die Kindknoten. |
| [ClassName](../../aspose.finance.xbrl.dom.html/htmlelement/classname) { get; set; } | Liest oder setzt das Klassenattribut des Elements. Dieses Attribut wurde umbenannt wegen Konflikten mit dem Schlüsselwort "class", das von vielen Sprachen verwendet wird. Siehe die Definition des Klassenattributs in HTML 4.01. |
| [Dir](../../aspose.finance.xbrl.dom.html/htmlelement/dir) { get; set; } | Liest oder setzt die Basisrichtung von richtungsneutralem Text und die Richtung von Tabellen. Siehe die Definition des dir-Attributs in HTML 4.01. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Liest das erste Kind dieses Knotens. Wenn ein solches Kind nicht existiert, wird null zurückgegeben. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Liest, ob dieser Knoten Kinder hat. |
| [Id](../../aspose.finance.xbrl.dom.html/htmlelement/id) { get; set; } | Liest oder setzt die Kennung des Elements. Siehe die Definition des id-Attributs in HTML 4.01. |
| [Lang](../../aspose.finance.xbrl.dom.html/htmlelement/lang) { get; set; } | Liest oder setzt den in RFC 1766 definierten Sprachcode. Siehe die Definition des lang-Attributs in HTML 4.01. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Liest das letzte Kind dieses Knotens. Wenn ein solches Kind nicht existiert, wird null zurückgegeben. |
| override [LocalName](../../aspose.finance.xbrl.dom/element/localname) { get; } | Liest den lokalen Namen des Elements. |
| override [NamespaceURI](../../aspose.finance.xbrl.dom/element/namespaceuri) { get; } | Liest den Namespace-URI des Elements. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Liest den Knoten, der diesem Knoten unmittelbar folgt. Wenn ein solcher Knoten nicht existiert, wird null zurückgegeben. |
| override [NodeName](../../aspose.finance.xbrl.dom/element/nodename) { get; } | Liest den Knotennamen des Elements. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Liest den Knotentyp. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Liest oder setzt den Wert dieses Knotens, abhängig von seinem Typ. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Gibt das Dokumentobjekt zurück, das mit diesem Knoten verknüpft ist. |
| [ParentElement](../../aspose.finance.xbrl.dom/element/parentelement) { get; } | Gibt das übergeordnete Element des Elements zurück. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Gibt den übergeordneten Knoten zurück. |
| override [Prefix](../../aspose.finance.xbrl.dom/element/prefix) { get; } | Gibt das Präfix des Elements zurück. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Gibt den Knoten zurück, der diesem Knoten unmittelbar vorausgeht. Wenn ein solcher Knoten nicht existiert, wird null zurückgegeben. |
| override [TextContent](../../aspose.finance.xbrl.dom/element/textcontent) { get; set; } | Gibt den Textinhalt des Elements zurück. |
| [Title](../../aspose.finance.xbrl.dom.html/htmlelement/title) { get; set; } | Liest oder setzt den Hinweis-Titel des Elements. Siehe die Definition des title-Attributs in HTML 4.01. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Fügt den Knoten newChild am Ende der Kindliste dieses Knotens hinzu. |
| [GetAttribute](../../aspose.finance.xbrl.dom/element/getattribute)(string) | Gibt einen Attributwert anhand des Namens zurück. |
| [GetAttributeNS](../../aspose.finance.xbrl.dom/element/getattributens)(string, string) | Gibt einen Attributwert anhand des lokalen Namens und der Namespace-URI zurück. |
| [HasAttribute](../../aspose.finance.xbrl.dom/element/hasattribute)(string) | Gibt true zurück, wenn ein Attribut mit dem angegebenen Namen auf diesem Element festgelegt ist oder einen Standardwert hat, andernfalls false. |
| [HasAttributeNS](../../aspose.finance.xbrl.dom/element/hasattributens)(string, string) | Gibt true zurück, wenn ein Attribut mit dem angegebenen lokalen Namen und der Namespace-URI auf diesem Element festgelegt ist oder einen Standardwert hat, andernfalls false. |
| [RemoveAttribute](../../aspose.finance.xbrl.dom/element/removeattribute)(string) | Entfernt ein Attribut anhand des Namens. |
| [RemoveAttributeNS](../../aspose.finance.xbrl.dom/element/removeattributens)(string, string) | Entfernt ein Attribut anhand des lokalen Namens und der Namespace-URI. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Entfernt den Kindknoten, der durch old child angegeben ist, aus der Kindliste. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Ersetzt den Kindknoten old child durch new child in der Kindliste und gibt den alten Kindknoten zurück. |
| [SetAttribute](../../aspose.finance.xbrl.dom/element/setattribute)(string, string) | Fügt ein neues Attribut hinzu. Wenn bereits ein Attribut mit diesem Namen im Element vorhanden ist, wird sein Wert auf den des value-Parameters geändert. |
| [SetAttributeNS](../../aspose.finance.xbrl.dom/element/setattributens)(string, string, string) | Fügt ein neues Attribut hinzu. Wenn bereits ein Attribut mit demselben lokalen Namen und derselben Namespace-URI im Element vorhanden ist, wird sein Präfix auf den Präfixteil des qualifiedName geändert und sein Wert auf den des value-Parameters gesetzt. |

### Siehe auch

* class [Element](../../aspose.finance.xbrl.dom/element)
* namespace [Aspose.Finance.Xbrl.Dom.Html](../../aspose.finance.xbrl.dom.html)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
