---
title: "XbrlInstance"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Un'istanza XBRL è un frammento XML con elemento radice che ha un tag xbrl. L'istanza XBRL contiene fatti di report aziendali, con ogni fatto corrispondente a un Concept./concept definito nel loro DTS di supporto. L'istanza XBRL contiene anche contesti e unità che forniscono informazioni aggiuntive necessarie per interpretare i fatti nell'istanza."
type: docs
weight: 8250
url: /it/net/aspose.finance.xbrl/xbrlinstance/
---
## XbrlInstance class

Un'istanza XBRL è un frammento XML con elemento radice che ha un tag xbrl. L'istanza XBRL contiene fatti di report aziendali, con ogni fatto corrispondente a un [`Concept`](../concept) definito nel loro DTS di supporto. L'istanza XBRL contiene anche contesti e unità che forniscono informazioni aggiuntive necessarie per interpretare i fatti nell'istanza.

```csharp
public class XbrlInstance
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl/xbrlinstance/arcrolereferences) { get; set; } | Ottiene o imposta la raccolta di oggetti [`ArcroleReference`](../arcrolereference) nell'istanza XBRL. |
| [Contexts](../../aspose.finance.xbrl/xbrlinstance/contexts) { get; set; } | Ottiene o imposta la raccolta di oggetti [`Context`](../context) nell'istanza XBRL. |
| [Facts](../../aspose.finance.xbrl/xbrlinstance/facts) { get; } | Ottiene la raccolta di oggetti [`Fact`](../fact) nell'istanza XBRL. |
| [FootnoteLinks](../../aspose.finance.xbrl/xbrlinstance/footnotelinks) { get; set; } | Ottiene o imposta la raccolta di oggetti [`FootnoteLink`](../footnotelink) nell'istanza XBRL. |
| [Items](../../aspose.finance.xbrl/xbrlinstance/items) { get; } | Ottiene la raccolta di oggetti [`Item`](../item) nell'istanza XBRL. |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/xbrlinstance/linkbaserefcollection) { get; } | Ottiene il [`LinkbaseRefCollection`](./linkbaserefcollection) nell'[`XbrlInstance`](../xbrlinstance). |
| [RoleReferences](../../aspose.finance.xbrl/xbrlinstance/rolereferences) { get; set; } | Ottiene o imposta la raccolta di oggetti [`RoleReference`](../rolereference) nell'istanza XBRL. |
| [SchemaLocation](../../aspose.finance.xbrl/xbrlinstance/schemalocation) { get; set; } | Ottiene o imposta la posizione dello schema |
| [SchemaRefs](../../aspose.finance.xbrl/xbrlinstance/schemarefs) { get; } | Ottiene la raccolta di SchemaRef. |
| [Units](../../aspose.finance.xbrl/xbrlinstance/units) { get; set; } | Ottiene o imposta la raccolta di oggetti [`Unit`](../unit) nell'istanza XBRL. |
| [ValidationErrors](../../aspose.finance.xbrl/xbrlinstance/validationerrors) { get; } | Ottiene la raccolta di errori di validazione. |
| [XbrlDocument](../../aspose.finance.xbrl/xbrlinstance/xbrldocument) { get; } | Ottieni il [`XbrlDocument`](./xbrldocument) che contiene questa istanza. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [CreateElement](../../aspose.finance.xbrl/xbrlinstance/createelement)(string, string, string) | Crea un nuovo elemento. |
| [GetAllLinkbaseRefCollections](../../aspose.finance.xbrl/xbrlinstance/getalllinkbaserefcollections)() | Ottieni tutte le raccolte di riferimenti linkbase nell'istanza XBRL e i riferimenti allo schema. |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getarcroletypebyuri)(string) | Restituisce l'ArcroleType che ha l'uri specificato. |
| [GetConceptById](../../aspose.finance.xbrl/xbrlinstance/getconceptbyid)(string) | Ottiene il concetto che ha l'ID specificato. |
| [GetConceptByLoc](../../aspose.finance.xbrl/xbrlinstance/getconceptbyloc)(Loc) | Ottiene il concetto tramite il localizzatore. |
| [GetConceptByName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyname)(string) | Ottiene il concetto che ha il nome specificato. |
| [GetConceptByUriAndName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyuriandname)(string, string) | Ottiene il concetto che ha l'URI e il nome specificati. |
| [GetContextById](../../aspose.finance.xbrl/xbrlinstance/getcontextbyid)(string) | Restituisce il contesto che ha l'id specificato. |
| [GetPresentationLinks](../../aspose.finance.xbrl/xbrlinstance/getpresentationlinks)(string, string) | Ottiene i collegamenti di presentazione nell'istanza XBRL. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getroletypebyuri)(string) | Ottiene il RoleType che ha l'uri specificato. |
| [GetUnitById](../../aspose.finance.xbrl/xbrlinstance/getunitbyid)(string) | Ottiene l'unità che ha l'id specificato. |
| [IsValid](../../aspose.finance.xbrl/xbrlinstance/isvalid)() | Verifica se questa istanza XBRL è valida. |
| [Validate](../../aspose.finance.xbrl/xbrlinstance/validate)() | Convalida questa istanza XBRL. |

### Vedi anche

* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
