---
title: "Dokument"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Das Dokument stellt das gesamte Inline‑XBRL‑Dokument dar. Konzeptuell ist es die Wurzel des Dokumentbaums und bietet den primären Zugriff auf die Daten des Dokuments."
type: docs
weight: 6690
url: /de/net/aspose.finance.xbrl.dom/document/
---
## Document class

Das Document repräsentiert das gesamte Inline‑xbrl‑Dokument. Konzeptionell ist es die Wurzel des Dokumentbaums und bietet den primären Zugriff auf die Daten des Dokuments.

```csharp
public class Document : Node
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Document](document)() | Der Standardkonstruktor. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Liest die absolute Basis-URI dieses Knotens oder null, wenn die Implementierung keine absolute URI ermitteln konnte. |
| [CharacterSet](../../aspose.finance.xbrl.dom/document/characterset) { get; } | Liest die Kodierung des Dokuments. |
| [ChildElements](../../aspose.finance.xbrl.dom/document/childelements) { get; } | Liest die untergeordneten Elemente. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Liest die Kindknoten. |
| [ContentType](../../aspose.finance.xbrl.dom/document/contenttype) { get; } | Liest den Inhaltstyp des Dokuments. |
| [DocumentElement](../../aspose.finance.xbrl.dom/document/documentelement) { get; } | Dies ist ein Komfortattribut, das direkten Zugriff auf den Kindknoten, der das Dokument‑Element des Dokuments ist, ermöglicht. |
| [DocumentURI](../../aspose.finance.xbrl.dom/document/documenturi) { get; } | Liest die URI des Dokuments. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Liest das erste Kind dieses Knotens. Wenn ein solches Kind nicht existiert, wird null zurückgegeben. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Liest, ob dieser Knoten Kinder hat. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Liest das letzte Kind dieses Knotens. Wenn ein solches Kind nicht existiert, wird null zurückgegeben. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Liest den lokalen Teil des qualifizierten Namens dieses Knotens. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Liest die Namespace‑URI dieses Knotens. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Liest den Knoten, der diesem Knoten unmittelbar folgt. Wenn ein solcher Knoten nicht existiert, wird null zurückgegeben. |
| override [NodeName](../../aspose.finance.xbrl.dom/document/nodename) { get; } | Liest den Knotennamen des Dokuments. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Liest den Knotentyp. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Liest oder setzt den Wert dieses Knotens, abhängig von seinem Typ. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Gibt das Dokumentobjekt zurück, das mit diesem Knoten verknüpft ist. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Gibt den übergeordneten Knoten zurück. |
| virtual [Prefix](../../aspose.finance.xbrl.dom/node/prefix) { get; set; } | Liest oder setzt das Namespace‑Präfix dieses Knotens. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Gibt den Knoten zurück, der diesem Knoten unmittelbar vorausgeht. Wenn ein solcher Knoten nicht existiert, wird null zurückgegeben. |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | Liest oder setzt den Textinhalt dieses Knotens und seiner Nachkommen. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Fügt den Knoten newChild am Ende der Kindliste dieses Knotens hinzu. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Entfernt den Kindknoten, der durch old child angegeben ist, aus der Kindliste. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Ersetzt den Kindknoten old child durch new child in der Kindliste und gibt den alten Kindknoten zurück. |

### Siehe auch

* class [Node](../node)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
