---
title: "Aspose.Finance.Xbrl"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: 
type: docs
weight: 210
url: /es/net/aspose.finance.xbrl/
---


## Clases

| Clase | Descripción |
| --- | --- |
| [Arc](./arc) | La clase abstracta base de Xlink con tipo Arc. |
| [ArcroleReference](./arcrolereference) | Esta clase se usa para resolver valores personalizados de arcrole que se utilizan en un Linkbase o una instancia XBRL. |
| [ArcroleType](./arcroletype) | Esta clase se usa para definir un tipo de rol de arco personalizado. |
| [CalculationArc](./calculationarc) | Esta clase es un [`Xlink`](../aspose.finance.xbrl/xlink) con tipo Arc. Define cómo los Conceptos se relacionan entre sí para propósitos de cálculo. |
| [CalculationLink](./calculationlink) | Esta clase describe relaciones de cálculo entre Conceptos en taxonomías. |
| [CalculationLinkbaseRef](./calculationlinkbaseref) | Esta clase se usa para la referencia del linkbase de cálculo. |
| [Concept](./concept) | Los Conceptos se definen de dos maneras equivalentes. En un sentido sintáctico, un concepto es una definición de elemento del XML Schema, definiendo que el elemento pertenezca al grupo de sustitución de elementos item o al grupo de sustitución de elementos tuple. A nivel semántico, un concepto es una definición de un tipo de hecho que puede reportarse sobre las actividades o la naturaleza de una actividad empresarial. |
| [Context](./context) | Esta clase contiene la entidad, el período y el escenario que colectivamente proporcionan el contexto apropiado para comprender los valores de los elementos. |
| [ContextEntity](./contextentity) | La entidad del [`Context`](../aspose.finance.xbrl/context). |
| [ContextPeriod](./contextperiod) | El período del [`Context`](../aspose.finance.xbrl/context). |
| [ContextSenario](./contextsenario) | El escenario del [`Context`](../aspose.finance.xbrl/context). |
| [DefinitionArc](./definitionarc) | Esta clase es un [`Xlink`](../aspose.finance.xbrl/xlink) con tipo Arc. Define varios tipos de relaciones entre Conceptos. |
| [DefinitionLink](./definitionlink) | Esta clase está destinada a contener una variedad de relaciones diversas entre Conceptos en taxonomías. |
| [DefinitionLinkbaseRef](./definitionlinkbaseref) | Esta clase se usa para la referencia de linkbase de definición. |
| [DimensionMember](./dimensionmember) | La clase representa un miembro de dimensión. Está definida en https://www.xbrl.org/specification/dimensions/rec-2012-01-25/dimensions-rec-2006-09-18+corrected-errata-2012-01-25-clean.html. |
| [Fact](./fact) | Un hecho puede ser simple, en cuyo caso sus valores deben expresarse como contenido simple, y los hechos pueden ser compuestos, en cuyo caso su valor se compone de otros hechos simples y/o compuestos. Los hechos simples se expresan usando [`Item`](../aspose.finance.xbrl/item). Los hechos compuestos se expresan usando [`Tuple`](../aspose.finance.xbrl/tuple)tuple. |
| [Footnote](./footnote) | Esta clase es un [`Xlink`](../aspose.finance.xbrl/xlink) con tipo Recurso. Es el único recurso permitido en [`FootnoteLink`](../aspose.finance.xbrl/footnotelink). |
| [FootnoteArc](./footnotearc) | Esta clase es un [`Xlink`](../aspose.finance.xbrl/xlink) con tipo Arco. Está contenida en FootnoteLink. |
| [FootnoteLink](./footnotelink) | Esta clase contiene Locators, recursos y arcos que describen relaciones irregulares entre hechos en una instancia XBRL. |
| [IOConfig](./ioconfig) |  |
| [Item](./item) | Un ítem es un elemento del grupo de sustitución para el elemento ítem XBRL. Contiene el valor del hecho simple y una referencia al contexto (y unidad para ítems numéricos) necesarios para interpretar correctamente ese hecho. |
| [Label](./label) | Esta clase es un [`Xlink`](../aspose.finance.xbrl/xlink) con tipo Recurso. Aunque cada taxonomía define un conjunto único de elementos que representan un conjunto de Conceptos de informes empresariales, la documentación XBRL legible por humanos para esos conceptos, incluidos las etiquetas (cadenas usadas como nombres legibles para cada concepto) y otra documentación explicativa, se encuentra en un elemento de recurso en la Linkbase de etiquetas. |
| [LabelArc](./labelarc) | Esta clase es un [`Xlink`](../aspose.finance.xbrl/xlink) con tipo Arco. Conecta Conceptos con recursos [`Label`](../aspose.finance.xbrl/label). |
| [LabelLink](./labellink) | Esta clase está destinada a contener relaciones entre Conceptos y documentación textual y etiquetas para esos conceptos. |
| [LabelLinkbaseRef](./labellinkbaseref) | Esta clase se usa para la referencia de linkbase de etiquetas. |
| [LinkbaseRef](./linkbaseref) | Esta clase se usa para la referencia de linkbase. |
| [LinkbaseRefCollection](./linkbaserefcollection) | Colección de referencias de linkbase de esquemas. |
| [LoadOptions](./loadoptions) | La clase base para configurar opciones en la carga de archivos para diferentes tipos. |
| [Loc](./loc) | Esta clase es un [`Xlink`](../aspose.finance.xbrl/xlink) con tipo Localizador. |
| [LocalCacheService](./localcacheservice) | Esta clase es un servicio de caché local para archivos externos de esquemas y linkbase. |
| [Locator](./locator) | La clase base abstracta de Xlink con tipo Localizador. |
| [PresentationArc](./presentationarc) | Esta clase es un [`Xlink`](../aspose.finance.xbrl/xlink) con tipo Arco. Define cómo los Conceptos se relacionan entre sí para la presentación. |
| [PresentationLink](./presentationlink) | Esta clase está destinada a describir relaciones de presentación entre Conceptos en taxonomías. |
| [PresentationLinkbaseRef](./presentationlinkbaseref) | Esta clase se usa para la referencia de linkbase de presentación. |
| [QualifiedName](./qualifiedname) | Tipo de esquema XML "QName" según lo definido en el espacio de nombres http://www.w3.org/2001/XMLSchema. |
| [Reference](./reference) | Esta clase es un [`Xlink`](../aspose.finance.xbrl/xlink) con tipo Recurso. Permite que las taxonomías XBRL fundamenten las definiciones de Conceptos en declaraciones autoritativas en literatura empresarial, financiera y contable publicada. |
| [ReferenceArc](./referencearc) | Esta clase es un [`Xlink`](../aspose.finance.xbrl/xlink) con tipo Arco. Conecta Conceptos con recursos de referencia. |
| [ReferenceLink](./referencelink) | Esta clase está destinada a contener relaciones entre Conceptos y referencias a declaraciones autoritativas en la literatura empresarial, financiera y contable publicada que dan significado a los conceptos. |
| [ReferenceLinkbaseRef](./referencelinkbaseref) | Esta clase se usa para la referencia de linkbase de referencias. |
| [ReferencePart](./referencepart) | El miembro hijo de [`Reference`](../aspose.finance.xbrl/reference). |
| [Resource](./resource) | La clase abstracta base de Xlink con tipo Resource. |
| [RoleReference](./rolereference) | Esta clase se usa en la instancia XBRL para referenciar las definiciones de cualquier valor de atributo de rol personalizado utilizado en enlaces de notas al pie en la instancia XBRL. |
| [RoleType](./roletype) | Esta clase se usa para definir un tipo de rol personalizado. |
| [SaveOptions](./saveoptions) | Representa opciones de guardado. |
| [SchemaRef](./schemaref) | Esta clase es una referencia a un esquema de taxonomía que se convierte en parte del DTS que soporta la instancia XBRL. |
| [SchemaRefCollection](./schemarefcollection) | Colección de referencias de esquemas. |
| [SecHtmlReportSaveOption](./sechtmlreportsaveoption) | Representa las opciones para guardar el informe HTML de SEC. |
| [SimpleLink](./simplelink) | Tipo simple Xlink. |
| [Tuple](./tuple) | Una tupla es un elemento del grupo de sustitución para el elemento de tupla XBRL. Las tuplas se utilizan para unir las partes de un hecho compuesto. Esas partes constituyentes son a su vez hechos, pero deben interpretarse a la luz de los demás. Por ejemplo, el nombre, la edad y la compensación de un director de una empresa deben agruparse para ser comprendidos correctamente. |
| [Unit](./unit) | Esta clase se usa para especificar las unidades en las que se ha medido un elemento numérico. |
| [XbrlDocument](./xbrldocument) | Un documento XBRL que contiene una o más instancias XBRL. |
| [XbrlException](./xbrlexception) | La excepción que se lanza cuando ocurre un error especificado de Aspose.Finance.Xbrl. |
| [XbrlInstance](./xbrlinstance) | Una instancia XBRL es un fragmento XML con un elemento raíz que tiene una etiqueta xbrl. La instancia XBRL contiene hechos de informes de negocio, donde cada hecho corresponde a un [`Concept`](../aspose.finance.xbrl/concept) definido en su DTS de soporte. La instancia XBRL también contiene contextos y unidades que proporcionan información adicional necesaria para interpretar los hechos en la instancia. |
| [XbrlInstanceCollection](./xbrlinstancecollection) | Colección de instancias XBRL. |
| [Xlink](./xlink) | Clase abstracta para todo tipo de enlaces en XBRL, como enlace simple, enlace extendido, etc. |
## Enumeración

| Enumeración | Descripción |
| --- | --- |
| [ArcUse](./arcuse) | El enumerado de uso de arco. |
| [ContextPeriodType](./contextperiodtype) | Enumerado de tipo [`ContextPeriod`](../aspose.finance.xbrl/contextperiod). |
| [ElementBalanceType](./elementbalancetype) | Enumerado de tipo de balance de [`Concept`](../aspose.finance.xbrl/concept). |
| [ElementPeriodType](./elementperiodtype) | Enumerado de tipo de período de [`Concept`](../aspose.finance.xbrl/concept). |
| [ElementSubstitutionGroup](./elementsubstitutiongroup) | Enumerado de tipo de sustitución de [`Concept`](../aspose.finance.xbrl/concept). |
| [ReferenceRole](./referencerole) | Enumerado de rol de referencia. |
| [SaveFormat](./saveformat) |  |
| [UnitType](./unittype) | El enumerado de tipo de unidad. |
| [XbrlExceptionType](./xbrlexceptiontype) | Representa el código de tipo de excepción personalizada. |
| [XlinkType](./xlinktype) | Enumerado de tipo Xlink. |

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
