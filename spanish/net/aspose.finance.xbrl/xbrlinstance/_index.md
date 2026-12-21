---
title: "XbrlInstance"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Una instancia XBRL es un fragmento XML con un elemento raíz que tiene una etiqueta xbrl. La instancia XBRL contiene hechos de informes empresariales, donde cada hecho corresponde a un Concept./concept definido en su DTS de soporte. La instancia XBRL también contiene contextos y unidades que proporcionan información adicional necesaria para interpretar los hechos en la instancia."
type: docs
weight: 8250
url: /es/net/aspose.finance.xbrl/xbrlinstance/
---
## XbrlInstance class

Una instancia XBRL es un fragmento XML con un elemento raíz que tiene una etiqueta xbrl. La instancia XBRL contiene hechos de informes empresariales, con cada hecho correspondiente a un [`Concept`](../concept) definido en su DTS de soporte. La instancia XBRL también contiene contextos y unidades que proporcionan información adicional necesaria para interpretar los hechos en la instancia.

```csharp
public class XbrlInstance
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl/xbrlinstance/arcrolereferences) { get; set; } | Obtiene o establece la colección de objetos [`ArcroleReference`](../arcrolereference) en la instancia XBRL. |
| [Contexts](../../aspose.finance.xbrl/xbrlinstance/contexts) { get; set; } | Obtiene o establece la colección de objetos [`Context`](../context) en la instancia XBRL. |
| [Facts](../../aspose.finance.xbrl/xbrlinstance/facts) { get; } | Obtiene la colección de objetos [`Fact`](../fact) en la instancia XBRL. |
| [FootnoteLinks](../../aspose.finance.xbrl/xbrlinstance/footnotelinks) { get; set; } | Obtiene o establece la colección de objetos [`FootnoteLink`](../footnotelink) en la instancia XBRL. |
| [Items](../../aspose.finance.xbrl/xbrlinstance/items) { get; } | Obtiene la colección de objetos [`Item`](../item) en la instancia XBRL. |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/xbrlinstance/linkbaserefcollection) { get; } | Obtiene la [`LinkbaseRefCollection`](./linkbaserefcollection) en la [`XbrlInstance`](../xbrlinstance). |
| [RoleReferences](../../aspose.finance.xbrl/xbrlinstance/rolereferences) { get; set; } | Obtiene o establece la colección de objetos [`RoleReference`](../rolereference) en la instancia XBRL. |
| [SchemaLocation](../../aspose.finance.xbrl/xbrlinstance/schemalocation) { get; set; } | Obtiene o establece la ubicación del esquema |
| [SchemaRefs](../../aspose.finance.xbrl/xbrlinstance/schemarefs) { get; } | Obtiene la colección SchemaRef. |
| [Units](../../aspose.finance.xbrl/xbrlinstance/units) { get; set; } | Obtiene o establece la colección de objetos [`Unit`](../unit) en la instancia XBRL. |
| [ValidationErrors](../../aspose.finance.xbrl/xbrlinstance/validationerrors) { get; } | Obtiene la colección de errores de validación. |
| [XbrlDocument](../../aspose.finance.xbrl/xbrlinstance/xbrldocument) { get; } | Obtiene el [`XbrlDocument`](./xbrldocument) que contiene esta instancia. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [CreateElement](../../aspose.finance.xbrl/xbrlinstance/createelement)(string, string, string) | Crea un nuevo elemento. |
| [GetAllLinkbaseRefCollections](../../aspose.finance.xbrl/xbrlinstance/getalllinkbaserefcollections)() | Obtiene todas las colecciones de referencias de linkbase en la instancia XBRL y las referencias de esquema. |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getarcroletypebyuri)(string) | Obtiene el ArcroleType que tiene el uri especificado. |
| [GetConceptById](../../aspose.finance.xbrl/xbrlinstance/getconceptbyid)(string) | Obtiene el concepto que tiene el id especificado. |
| [GetConceptByLoc](../../aspose.finance.xbrl/xbrlinstance/getconceptbyloc)(Loc) | Obtiene el concepto por el localizador. |
| [GetConceptByName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyname)(string) | Obtiene el concepto que tiene el nombre especificado. |
| [GetConceptByUriAndName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyuriandname)(string, string) | Obtiene el concepto que tiene el URI y el nombre especificados. |
| [GetContextById](../../aspose.finance.xbrl/xbrlinstance/getcontextbyid)(string) | Obtiene el contexto que tiene el id especificado. |
| [GetPresentationLinks](../../aspose.finance.xbrl/xbrlinstance/getpresentationlinks)(string, string) | Obtiene los enlaces de presentación en la instancia XBRL. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getroletypebyuri)(string) | Obtiene el RoleType que tiene el uri especificado. |
| [GetUnitById](../../aspose.finance.xbrl/xbrlinstance/getunitbyid)(string) | Obtiene la unidad que tiene el id especificado. |
| [IsValid](../../aspose.finance.xbrl/xbrlinstance/isvalid)() | Comprueba si esta instancia XBRL es válida. |
| [Validate](../../aspose.finance.xbrl/xbrlinstance/validate)() | Valida esta instancia XBRL. |

### Ver también

* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
