---
title: "XbrlInstance"
second_title: "Aspose.Finance för .NET API-referens"
description: "XBRL-instans är ett XML-fragment med rot-element som har en xbrl-tagg. XBRL-instans innehåller affärsrapportfakta där varje faktum motsvarar ett Concept./concept som definieras i deras stödjande DTS. XBRL-instans innehåller också kontexter och enheter som tillhandahåller ytterligare information som behövs för att tolka faktumen i instansen."
type: docs
weight: 8250
url: /sv/net/aspose.finance.xbrl/xbrlinstance/
---
## XbrlInstance class

XBRL-instans är ett XML-fragment med rot-element som har en xbrl-tagg. XBRL-instans innehåller affärsrapportfakta, där varje faktum motsvarar en [`Concept`](../concept) som definieras i deras stödjande DTS. XBRL-instans innehåller också kontexter och enheter som tillhandahåller ytterligare information som behövs för att tolka faktumen i instansen.

```csharp
public class XbrlInstance
```

## Egenskaper

| Namn | Beskrivning |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl/xbrlinstance/arcrolereferences) { get; set; } | Hämtar eller anger samlingen av [`ArcroleReference`](../arcrolereference)-objekt i XBRL-instansen. |
| [Contexts](../../aspose.finance.xbrl/xbrlinstance/contexts) { get; set; } | Hämtar eller anger samlingen av [`Context`](../context)-objekt i XBRL-instansen. |
| [Facts](../../aspose.finance.xbrl/xbrlinstance/facts) { get; } | Hämtar samlingen av [`Fact`](../fact)-objekt i XBRL-instansen. |
| [FootnoteLinks](../../aspose.finance.xbrl/xbrlinstance/footnotelinks) { get; set; } | Hämtar eller anger samlingen av [`FootnoteLink`](../footnotelink)-objekt i XBRL-instansen. |
| [Items](../../aspose.finance.xbrl/xbrlinstance/items) { get; } | Hämtar samlingen av [`Item`](../item)-objekt i XBRL‑instansen. |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/xbrlinstance/linkbaserefcollection) { get; } | Hämtar [`LinkbaseRefCollection`](./linkbaserefcollection) i [`XbrlInstance`](../xbrlinstance). |
| [RoleReferences](../../aspose.finance.xbrl/xbrlinstance/rolereferences) { get; set; } | Hämtar eller anger samlingen av [`RoleReference`](../rolereference)-objekt i XBRL‑instansen. |
| [SchemaLocation](../../aspose.finance.xbrl/xbrlinstance/schemalocation) { get; set; } | Hämtar eller anger schemalokationen |
| [SchemaRefs](../../aspose.finance.xbrl/xbrlinstance/schemarefs) { get; } | Hämtar SchemaRef‑samlingen. |
| [Units](../../aspose.finance.xbrl/xbrlinstance/units) { get; set; } | Hämtar eller anger samlingen av [`Unit`](../unit)-objekt i XBRL‑instansen. |
| [ValidationErrors](../../aspose.finance.xbrl/xbrlinstance/validationerrors) { get; } | Hämtar samlingen av valideringsfel. |
| [XbrlDocument](../../aspose.finance.xbrl/xbrlinstance/xbrldocument) { get; } | Hämta [`XbrlDocument`](./xbrldocument) som innehåller denna instans. |

## Metoder

| Namn | Beskrivning |
| --- | --- |
| [CreateElement](../../aspose.finance.xbrl/xbrlinstance/createelement)(string, string, string) | Skapa ett nytt element. |
| [GetAllLinkbaseRefCollections](../../aspose.finance.xbrl/xbrlinstance/getalllinkbaserefcollections)() | Hämta alla linkbase‑referenssamlingar i XBRL‑instansen och schemareferenser. |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getarcroletypebyuri)(string) | Hämtar ArcroleType som har den angivna uri:n. |
| [GetConceptById](../../aspose.finance.xbrl/xbrlinstance/getconceptbyid)(string) | Hämtar konceptet som har det angivna id:t. |
| [GetConceptByLoc](../../aspose.finance.xbrl/xbrlinstance/getconceptbyloc)(Loc) | Hämtar konceptet via lokatorn. |
| [GetConceptByName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyname)(string) | Hämtar konceptet som har det angivna namnet. |
| [GetConceptByUriAndName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyuriandname)(string, string) | Hämtar konceptet som har den angivna URI:n och namnet. |
| [GetContextById](../../aspose.finance.xbrl/xbrlinstance/getcontextbyid)(string) | Hämtar kontexten som har det angivna id:t. |
| [GetPresentationLinks](../../aspose.finance.xbrl/xbrlinstance/getpresentationlinks)(string, string) | Hämtar presentationslänkarna i XBRL‑instansen. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getroletypebyuri)(string) | Hämtar RoleType som har den angivna uri:n. |
| [GetUnitById](../../aspose.finance.xbrl/xbrlinstance/getunitbyid)(string) | Hämtar enheten som har det angivna id:t. |
| [IsValid](../../aspose.finance.xbrl/xbrlinstance/isvalid)() | Kontrollerar om denna XBRL‑instans är giltig. |
| [Validate](../../aspose.finance.xbrl/xbrlinstance/validate)() | Validerar denna XBRL‑instans. |

### Se även

* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
