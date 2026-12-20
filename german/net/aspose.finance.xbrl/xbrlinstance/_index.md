---
title: "XbrlInstance"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Eine XBRL-Instanz ist ein XML‑Fragment mit einem Wurzelelement, das ein xbrl‑Tag besitzt. Die XBRL‑Instanz enthält Geschäftsbericht‑Fakten, wobei jeder Fakt einem Concept./concept entspricht, das in ihrem unterstützenden DTS definiert ist. Die XBRL‑Instanz enthält außerdem Kontexte und Einheiten, die zusätzliche Informationen bereitstellen, die zur Interpretation der Fakten in der Instanz erforderlich sind."
type: docs
weight: 8250
url: /de/net/aspose.finance.xbrl/xbrlinstance/
---
## XbrlInstance class

Eine XBRL‑Instanz ist ein XML‑Fragment mit einem Wurzelelement, das ein xbrl‑Tag besitzt. Die XBRL‑Instanz enthält Geschäftsbericht‑Fakten, wobei jeder Fakt einem [`Concept`](../concept) entspricht, das in ihrem unterstützenden DTS definiert ist. Die XBRL‑Instanz enthält außerdem Kontexte und Einheiten, die zusätzliche Informationen bereitstellen, die zur Interpretation der Fakten in der Instanz erforderlich sind.

```csharp
public class XbrlInstance
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl/xbrlinstance/arcrolereferences) { get; set; } | Liest oder setzt die Sammlung von [`ArcroleReference`](../arcrolereference)-Objekten in der XBRL‑Instanz. |
| [Contexts](../../aspose.finance.xbrl/xbrlinstance/contexts) { get; set; } | Liest oder setzt die Sammlung von [`Context`](../context)-Objekten in der XBRL‑Instanz. |
| [Facts](../../aspose.finance.xbrl/xbrlinstance/facts) { get; } | Ruft die Sammlung von [`Fact`](../fact)-Objekten in der XBRL-Instanz ab. |
| [FootnoteLinks](../../aspose.finance.xbrl/xbrlinstance/footnotelinks) { get; set; } | Ruft die Sammlung von [`FootnoteLink`](../footnotelink)-Objekten in der XBRL-Instanz ab oder legt sie fest. |
| [Items](../../aspose.finance.xbrl/xbrlinstance/items) { get; } | Ruft die Sammlung von [`Item`](../item)-Objekten in der XBRL-Instanz ab. |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/xbrlinstance/linkbaserefcollection) { get; } | Ruft die [`LinkbaseRefCollection`](./linkbaserefcollection) in der [`XbrlInstance`](../xbrlinstance) ab. |
| [RoleReferences](../../aspose.finance.xbrl/xbrlinstance/rolereferences) { get; set; } | Ruft die Sammlung von [`RoleReference`](../rolereference)-Objekten in der XBRL-Instanz ab oder legt sie fest. |
| [SchemaLocation](../../aspose.finance.xbrl/xbrlinstance/schemalocation) { get; set; } | Ruft den Speicherort des Schemas ab oder legt ihn fest |
| [SchemaRefs](../../aspose.finance.xbrl/xbrlinstance/schemarefs) { get; } | Ruft die SchemaRef-Sammlung ab. |
| [Units](../../aspose.finance.xbrl/xbrlinstance/units) { get; set; } | Ruft die Sammlung von [`Unit`](../unit)-Objekten in der XBRL-Instanz ab oder legt sie fest. |
| [ValidationErrors](../../aspose.finance.xbrl/xbrlinstance/validationerrors) { get; } | Ruft die Sammlung von Validierungsfehlern ab. |
| [XbrlDocument](../../aspose.finance.xbrl/xbrlinstance/xbrldocument) { get; } | Ruft das [`XbrlDocument`](./xbrldocument) ab, das diese Instanz enthält. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [CreateElement](../../aspose.finance.xbrl/xbrlinstance/createelement)(string, string, string) | Erstellt ein neues Element. |
| [GetAllLinkbaseRefCollections](../../aspose.finance.xbrl/xbrlinstance/getalllinkbaserefcollections)() | Ruft alle Linkbase-Referenzsammlungen in der XBRL-Instanz und Schema-Referenzen ab. |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getarcroletypebyuri)(string) | Liefert den ArcroleType, der die angegebene URI hat. |
| [GetConceptById](../../aspose.finance.xbrl/xbrlinstance/getconceptbyid)(string) | Liefert das Konzept, das die angegebene ID hat. |
| [GetConceptByLoc](../../aspose.finance.xbrl/xbrlinstance/getconceptbyloc)(Loc) | Liefert das Konzept anhand des Locators. |
| [GetConceptByName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyname)(string) | Liefert das Konzept, das den angegebenen Namen hat. |
| [GetConceptByUriAndName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyuriandname)(string, string) | Ruft das Konzept ab, das die angegebene URI und den Namen hat. |
| [GetContextById](../../aspose.finance.xbrl/xbrlinstance/getcontextbyid)(string) | Liefert den Kontext, der die angegebene ID hat. |
| [GetPresentationLinks](../../aspose.finance.xbrl/xbrlinstance/getpresentationlinks)(string, string) | Ruft die Präsentationslinks in der XBRL-Instanz ab. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getroletypebyuri)(string) | Liefert den RoleType, der die angegebene URI hat. |
| [GetUnitById](../../aspose.finance.xbrl/xbrlinstance/getunitbyid)(string) | Liefert die Einheit, die die angegebene ID hat. |
| [IsValid](../../aspose.finance.xbrl/xbrlinstance/isvalid)() | Prüft, ob diese XBRL-Instanz gültig ist. |
| [Validate](../../aspose.finance.xbrl/xbrlinstance/validate)() | Validiert diese XBRL-Instanz. |

### Siehe auch

* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
