---
title: "Node"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Die Node‑Klasse ist der primäre Datentyp für das gesamte Document‑Objektmodell. Sie repräsentiert einen einzelnen Knoten im Dokumentbaum."
type: docs
weight: 7460
url: /de/net/aspose.finance.xbrl.dom/node/
---
## Node class

Die Node‑Klasse ist der primäre Datentyp für das gesamte Document‑Objektmodell. Sie repräsentiert einen einzelnen Knoten im Dokumentbaum.

```csharp
public abstract class Node
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Liest die absolute Basis-URI dieses Knotens oder null, wenn die Implementierung keine absolute URI ermitteln konnte. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Liest die Kindknoten. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Liest das erste Kind dieses Knotens. Wenn ein solches Kind nicht existiert, wird null zurückgegeben. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Liest, ob dieser Knoten Kinder hat. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Liest das letzte Kind dieses Knotens. Wenn ein solches Kind nicht existiert, wird null zurückgegeben. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Liest den lokalen Teil des qualifizierten Namens dieses Knotens. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Liest die Namespace‑URI dieses Knotens. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Liest den Knoten, der diesem Knoten unmittelbar folgt. Wenn ein solcher Knoten nicht existiert, wird null zurückgegeben. |
| abstract [NodeName](../../aspose.finance.xbrl.dom/node/nodename) { get; } | Liest den Knotennamen, abhängig von seinem Typ. |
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

## Felder

| Name | Beschreibung |
| --- | --- |
| const [COMMENT_NODE](../../aspose.finance.xbrl.dom/node/comment_node) | Kommentar‑Knotentyp. |
| const [DOCUMENT_NODE](../../aspose.finance.xbrl.dom/node/document_node) | Dokument‑Knotentyp. |
| const [DOCUMENT_TYPE_NODE](../../aspose.finance.xbrl.dom/node/document_type_node) | Dokumenttyp‑Knotentyp. |
| const [ELEMENT_NODE](../../aspose.finance.xbrl.dom/node/element_node) | Element‑Knotentyp. |
| const [PROCESSING_INSTRUCTION_NODE](../../aspose.finance.xbrl.dom/node/processing_instruction_node) | Verarbeitungsanweisungs‑Knotentyp. |
| const [TEXT_NODE](../../aspose.finance.xbrl.dom/node/text_node) | Text‑Knotentyp. |

### Siehe auch

* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
