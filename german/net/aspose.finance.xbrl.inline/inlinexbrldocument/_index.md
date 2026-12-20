---
title: "InlineXbrlDocument"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Ein Inline-XBRL-Dokument."
type: docs
weight: 7790
url: /de/net/aspose.finance.xbrl.inline/inlinexbrldocument/
---
## InlineXbrlDocument class

Ein Inline-XBRL-Dokument.

```csharp
public class InlineXbrlDocument : Document
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [InlineXbrlDocument](inlinexbrldocument#constructor)(string) | Initialisiert eine neue Instanz der Klasse [`InlineXbrlDocument`](../inlinexbrldocument) und öffnet eine Datei. |
| [InlineXbrlDocument](inlinexbrldocument#constructor_1)(string, LoadOptions) | Initialisiert eine neue Instanz der Klasse [`InlineXbrlDocument`](../inlinexbrldocument) und öffnet eine Datei. |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl.inline/inlinexbrldocument/arcrolereferences) { get; } | Liefert die Sammlung von [`ArcroleReference`](../../aspose.finance.xbrl/arcrolereference) im Inline‑XBRL-Dokument. |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Liest die absolute Basis-URI dieses Knotens oder null, wenn die Implementierung keine absolute URI ermitteln konnte. |
| [CharacterSet](../../aspose.finance.xbrl.dom/document/characterset) { get; } | Liest die Kodierung des Dokuments. |
| [ChildElements](../../aspose.finance.xbrl.dom/document/childelements) { get; } | Liest die untergeordneten Elemente. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Liest die Kindknoten. |
| [ContentType](../../aspose.finance.xbrl.dom/document/contenttype) { get; } | Liest den Inhaltstyp des Dokuments. |
| [Contexts](../../aspose.finance.xbrl.inline/inlinexbrldocument/contexts) { get; } | Liefert die Sammlung von [`Context`](../../aspose.finance.xbrl/context) im Inline‑XBRL-Dokument. |
| [Continuations](../../aspose.finance.xbrl.inline/inlinexbrldocument/continuations) { get; } | Liefert die Sammlung von [`InlineContinuation`](../inlinecontinuation) im Inline‑XBRL-Dokument. |
| [DocumentElement](../../aspose.finance.xbrl.dom/document/documentelement) { get; } | Dies ist ein Komfortattribut, das direkten Zugriff auf den Kindknoten, der das Dokument‑Element des Dokuments ist, ermöglicht. |
| [DocumentURI](../../aspose.finance.xbrl.dom/document/documenturi) { get; } | Liest die URI des Dokuments. |
| [Facts](../../aspose.finance.xbrl.inline/inlinexbrldocument/facts) { get; } | Liefert die Sammlung von [`InlineFact`](../inlinefact) im Inline‑XBRL-Dokument. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Liest das erste Kind dieses Knotens. Wenn ein solches Kind nicht existiert, wird null zurückgegeben. |
| [Footnotes](../../aspose.finance.xbrl.inline/inlinexbrldocument/footnotes) { get; } | Liefert die Sammlung von [`InlineFootnote`](../inlinefootnote) im Inline‑XBRL-Dokument. |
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
| [References](../../aspose.finance.xbrl.inline/inlinexbrldocument/references) { get; } | Liefert die [`InlineReferences`](../inlinereferences) im Inline‑XBRL-Dokument. |
| [Relationships](../../aspose.finance.xbrl.inline/inlinexbrldocument/relationships) { get; } | Liefert die Sammlung von [`InlineRelationship`](../inlinerelationship) im Inline‑XBRL-Dokument. |
| [RoleReferences](../../aspose.finance.xbrl.inline/inlinexbrldocument/rolereferences) { get; } | Liefert die Sammlung von [`RoleReference`](../../aspose.finance.xbrl/rolereference) im Inline‑XBRL-Dokument. |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | Liest oder setzt den Textinhalt dieses Knotens und seiner Nachkommen. |
| [Units](../../aspose.finance.xbrl.inline/inlinexbrldocument/units) { get; } | Liefert die Sammlung von [`Unit`](../../aspose.finance.xbrl/unit) im Inline‑XBRL-Dokument. |
| [ValidationErrors](../../aspose.finance.xbrl.inline/inlinexbrldocument/validationerrors) { get; set; } | Liefert die Sammlung von [`ValidationError`](../../aspose.finance.xbrl.validator/validationerror) im Inline‑XBRL-Dokument. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Fügt den Knoten newChild am Ende der Kindliste dieses Knotens hinzu. |
| [CreateHtmlElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createhtmlelement)(string, string) | Erstellt ein Html-Element. |
| [CreateInlineXbrlElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createinlinexbrlelement)(string, string) | Erstellt ein Inline‑XBRL-Element. |
| [CreateXbrlInstanceElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createxbrlinstanceelement)(string, string) | Erstellt ein XBRL-Instanz-Element. |
| [CreateXbrlLinkbaseElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createxbrllinkbaseelement)(string, string) | Erstellt ein XBRL-Linkbase-Element. |
| [ExportToXbrl](../../aspose.finance.xbrl.inline/inlinexbrldocument/exporttoxbrl#exporttoxbrl)() | Exportiere zum XbrlDocument-Objekt. |
| [ExportToXbrl](../../aspose.finance.xbrl.inline/inlinexbrldocument/exporttoxbrl#exporttoxbrl_1)(Stream) | Exportiere in den xbrl-Stream. |
| [ExportToXbrl](../../aspose.finance.xbrl.inline/inlinexbrldocument/exporttoxbrl#exporttoxbrl_2)(string) | Exportiere in die xbrl-Datei. |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl.inline/inlinexbrldocument/getarcroletypebyuri)(string) | Liefert den ArcroleType, der die angegebene URI hat. |
| [GetConceptById](../../aspose.finance.xbrl.inline/inlinexbrldocument/getconceptbyid)(string) | Liefert den Kontext, der die angegebene ID hat. |
| [GetConceptByLoc](../../aspose.finance.xbrl.inline/inlinexbrldocument/getconceptbyloc)(Loc) | Liefert das Konzept anhand des Locators. |
| [GetConceptByName](../../aspose.finance.xbrl.inline/inlinexbrldocument/getconceptbyname)(string) | Liefert das Konzept, das den angegebenen Namen hat. |
| [GetContextById](../../aspose.finance.xbrl.inline/inlinexbrldocument/getcontextbyid)(string) | Liefert den Kontext, der die angegebene ID hat. |
| [GetContinuationChainByContinuationReference](../../aspose.finance.xbrl.inline/inlinexbrldocument/getcontinuationchainbycontinuationreference)(string) | Liefert die Fortsetzungskette gemäß der Fortsetzungsreferenz. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl.inline/inlinexbrldocument/getroletypebyuri)(string) | Liefert den RoleType, der die angegebene URI hat. |
| [GetUnitById](../../aspose.finance.xbrl.inline/inlinexbrldocument/getunitbyid)(string) | Liefert die Einheit, die die angegebene ID hat. |
| [IsValid](../../aspose.finance.xbrl.inline/inlinexbrldocument/isvalid)() | Überprüft, ob dieses Inline-XBRL-Dokument gültig ist. |
| [RefreshInlineXbrlObjects](../../aspose.finance.xbrl.inline/inlinexbrldocument/refreshinlinexbrlobjects)() | Wenn Inline-XBRL-Elemente im DOM-Baum hinzugefügt, aktualisiert oder entfernt werden, sollte diese Methode aufgerufen werden, um Inline-XBRL-Objekte zu aktualisieren. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Entfernt den Kindknoten, der durch old child angegeben ist, aus der Kindliste. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Ersetzt den Kindknoten old child durch new child in der Kindliste und gibt den alten Kindknoten zurück. |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save)(Stream) | Erstellt und speichert die Inline-XBRL-Datei im Stream. |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save_2)(string) | Erstellt und speichert die Inline-XBRL-Datei auf dem Datenträger. |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save_1)(Stream, SaveOptions) | Erstellt und speichert die Inline-XBRL-Datei im Stream. |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save_3)(string, SaveOptions) | Erstellt und speichert die Inline-XBRL-Datei auf dem Datenträger. |
| [Validate](../../aspose.finance.xbrl.inline/inlinexbrldocument/validate)() | Validiert dieses Inline-XBRL-Dokument. |

### Siehe auch

* class [Document](../../aspose.finance.xbrl.dom/document)
* namespace [Aspose.Finance.Xbrl.Inline](../../aspose.finance.xbrl.inline)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
