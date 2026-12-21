---
title: "XbrlInstance"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "XBRL instance is XML-fragment met een root‑element dat een xbrl‑tag heeft. XBRL instance bevat bedrijfsrapport‑feiten waarbij elk feit overeenkomt met een Concept./concept dat is gedefinieerd in hun ondersteunende DTS. XBRL instance bevat ook contexten en eenheden die aanvullende informatie bieden die nodig is om de feiten in de instance te interpreteren."
type: docs
weight: 8250
url: /nl/net/aspose.finance.xbrl/xbrlinstance/
---
## XbrlInstance class

XBRL instance is XML-fragment met een root‑element dat een xbrl‑tag heeft. XBRL instance bevat bedrijfsrapport‑feiten, waarbij elk feit overeenkomt met een [`Concept`](../concept) dat is gedefinieerd in hun ondersteunende DTS. XBRL instance bevat ook contexten en eenheden die aanvullende informatie bieden die nodig is om de feiten in de instance te interpreteren.

```csharp
public class XbrlInstance
```

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl/xbrlinstance/arcrolereferences) { get; set; } | Haalt op of stelt de collectie van [`ArcroleReference`](../arcrolereference)-objecten in de XBRL instance in. |
| [Contexts](../../aspose.finance.xbrl/xbrlinstance/contexts) { get; set; } | Haalt op of stelt de collectie van [`Context`](../context)-objecten in de XBRL instance in. |
| [Facts](../../aspose.finance.xbrl/xbrlinstance/facts) { get; } | Haalt de collectie van [`Fact`](../fact)-objecten op in de XBRL instance. |
| [FootnoteLinks](../../aspose.finance.xbrl/xbrlinstance/footnotelinks) { get; set; } | Haalt op of stelt de collectie van [`FootnoteLink`](../footnotelink)-objecten in de XBRL instance in. |
| [Items](../../aspose.finance.xbrl/xbrlinstance/items) { get; } | Haalt de collectie van [`Item`](../item)-objecten op in de XBRL instance. |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/xbrlinstance/linkbaserefcollection) { get; } | Haalt de [`LinkbaseRefCollection`](./linkbaserefcollection) op in de [`XbrlInstance`](../xbrlinstance). |
| [RoleReferences](../../aspose.finance.xbrl/xbrlinstance/rolereferences) { get; set; } | Haalt op of stelt de collectie van [`RoleReference`](../rolereference) objecten in de XBRL‑instantie in. |
| [SchemaLocation](../../aspose.finance.xbrl/xbrlinstance/schemalocation) { get; set; } | Haalt op of stelt de schemalocatie in. |
| [SchemaRefs](../../aspose.finance.xbrl/xbrlinstance/schemarefs) { get; } | Haalt de SchemaRef‑collectie op. |
| [Units](../../aspose.finance.xbrl/xbrlinstance/units) { get; set; } | Haalt op of stelt de collectie van [`Unit`](../unit) objecten in de XBRL‑instantie in. |
| [ValidationErrors](../../aspose.finance.xbrl/xbrlinstance/validationerrors) { get; } | Haalt de collectie van validatiefouten op. |
| [XbrlDocument](../../aspose.finance.xbrl/xbrlinstance/xbrldocument) { get; } | Haalt het [`XbrlDocument`](./xbrldocument) op dat deze instantie bevat. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [CreateElement](../../aspose.finance.xbrl/xbrlinstance/createelement)(string, string, string) | Maak een nieuw element aan. |
| [GetAllLinkbaseRefCollections](../../aspose.finance.xbrl/xbrlinstance/getalllinkbaserefcollections)() | Haalt alle linkbase‑referentiecollecties in de XBRL‑instantie en schemareferenties op. |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getarcroletypebyuri)(string) | Haalt het ArcroleType op dat de opgegeven uri heeft. |
| [GetConceptById](../../aspose.finance.xbrl/xbrlinstance/getconceptbyid)(string) | Haalt het concept op dat de opgegeven id heeft. |
| [GetConceptByLoc](../../aspose.finance.xbrl/xbrlinstance/getconceptbyloc)(Loc) | Haalt het concept op via de locator. |
| [GetConceptByName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyname)(string) | Haalt het concept op dat de gespecificeerde naam heeft. |
| [GetConceptByUriAndName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyuriandname)(string, string) | Haalt het concept op dat de opgegeven uri en naam heeft. |
| [GetContextById](../../aspose.finance.xbrl/xbrlinstance/getcontextbyid)(string) | Haalt de context op die de opgegeven id heeft. |
| [GetPresentationLinks](../../aspose.finance.xbrl/xbrlinstance/getpresentationlinks)(string, string) | Haalt de presentatielinks in de XBRL‑instantie op. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getroletypebyuri)(string) | Haalt het RoleType op dat de gespecificeerde uri heeft. |
| [GetUnitById](../../aspose.finance.xbrl/xbrlinstance/getunitbyid)(string) | Haalt de eenheid op die de gespecificeerde id heeft. |
| [IsValid](../../aspose.finance.xbrl/xbrlinstance/isvalid)() | Controleert of deze XBRL‑instantie geldig is. |
| [Validate](../../aspose.finance.xbrl/xbrlinstance/validate)() | Valideert deze XBRL‑instantie. |

### Zie ook

* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
