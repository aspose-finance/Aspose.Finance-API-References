---
title: "Kommentar"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Erbt von CharacterData und repräsentiert den Inhalt eines Kommentars."
type: docs
weight: 6680
url: /de/net/aspose.finance.xbrl.dom/comment/
---
## Comment class

Erbt von CharacterData und repräsentiert den Inhalt eines Kommentars.

```csharp
public class Comment : CharacterData
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Liest die absolute Basis-URI dieses Knotens oder null, wenn die Implementierung keine absolute URI ermitteln konnte. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Liest die Kindknoten. |
| [Data](../../aspose.finance.xbrl.dom/characterdata/data) { get; set; } | Liest oder setzt die Zeichendaten des Knotens, der dieses Interface implementiert. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Liest das erste Kind dieses Knotens. Wenn ein solches Kind nicht existiert, wird null zurückgegeben. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Liest, ob dieser Knoten Kinder hat. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Liest das letzte Kind dieses Knotens. Wenn ein solches Kind nicht existiert, wird null zurückgegeben. |
| [Length](../../aspose.finance.xbrl.dom/characterdata/length) { get; } | Liest die Anzahl der verfügbaren 16‑Bit‑Einheiten in den Daten. Dieser Wert kann Null sein, d. h. CharacterData‑Knoten können leer sein. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Liest den lokalen Teil des qualifizierten Namens dieses Knotens. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Liest die Namespace‑URI dieses Knotens. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Liest den Knoten, der diesem Knoten unmittelbar folgt. Wenn ein solcher Knoten nicht existiert, wird null zurückgegeben. |
| override [NodeName](../../aspose.finance.xbrl.dom/comment/nodename) { get; } | Liefert den Knotennamen des Kommentars. |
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
| virtual [AppendData](../../aspose.finance.xbrl.dom/characterdata/appenddata)(string) | Fügt die Zeichenkette am Ende der Zeichendaten des Knotens an. |
| virtual [DeleteData](../../aspose.finance.xbrl.dom/characterdata/deletedata)(int, int) | Entfernt einen Bereich von Inhalten aus dem Knoten. |
| virtual [InsertData](../../aspose.finance.xbrl.dom/characterdata/insertdata)(int, string) | Fügt eine Zeichenkette an der angegebenen Position ein. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Entfernt den Kindknoten, der durch old child angegeben ist, aus der Kindliste. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Ersetzt den Kindknoten old child durch new child in der Kindliste und gibt den alten Kindknoten zurück. |
| virtual [ReplaceData](../../aspose.finance.xbrl.dom/characterdata/replacedata)(int, int, string) | Ersetzt die Zeichen, beginnend an der angegebenen Position, durch die angegebene Zeichenkette. |
| virtual [Substring](../../aspose.finance.xbrl.dom/characterdata/substring)(int, int) | Extrahiert einen Datenbereich aus dem Knoten. |

### Siehe auch

* class [CharacterData](../characterdata)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
