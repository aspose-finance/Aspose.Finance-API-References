---
title: "ValidationErrorCode"
second_title: "Referencia de la API de Aspose.Finance para .NET"
description: "Enumeración de códigos de error de validación."
type: docs
weight: 8210
url: /es/net/aspose.finance.xbrl.validator/validationerrorcode/
---
## ValidationErrorCode enumeration

Enumeración de códigos de error de validación.

```csharp
public enum ValidationErrorCode
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| SchemaRefNoTypeSimple | `0` | El tipo SchemaRef DEBE aparecer y DEBE tener el contenido fijo "simple". |
| SchemaRefNoHref | `1` | SchemaRef DEBE tener un atributo href. |
| ContextNoId | `2` | El id del Context DEBE incluir el atributo id. |
| ContextNoEntity | `3` | El elemento entity es contenido requerido del elemento context. |
| ContextEntityNoIdentifier | `4` | El elemento entity DEBE contener un elemento identifier. |
| ContextPeriodNoStartTime | `5` | El tipo Context peroid es duración, pero no tiene fecha de inicio. |
| ContextPeriodNoEndTime | `6` | El tipo Context peroid es duración, pero no tiene fecha de fin. |
| ContextPeriodStartAfterEnd | `7` | El tipo Context peroid es duración, pero la fecha de fin es anterior a la fecha de inicio. |
| ContextInstantNoTime | `8` | El tipo Context peroid es instantáneo, pero no tiene fecha instantánea. |
| ContextScenarioXbrlNamespace | `9` | El escenario Context no puede tener un nodo de espacio de nombres xbrl. |
| ContextScenarioXbrlSubstitutionGroup | `10` | El escenario Context no puede tener un elemento en el grupo de sustitución para los elementos definidos en el espacio de nombres xbrl. |
| ContextScenarioEmpty | `11` | El escenario Context no puede estar vacío" |
| ContextSegmentXbrlNamespace | `12` | El segmento Context no puede tener un nodo de espacio de nombres xbrl. |
| ContextSegmentXbrlSubstitutionGroup | `13` | El segmento de contexto no puede tener un elemento en el grupo de sustitución para los elementos definidos en el espacio de nombres xbrl. |
| ContextSegmentEmpty | `14` | El segmento de contexto no puede estar vacío |
| ItemNoContext | `15` | El elemento debe tener un contexto. |
| ItemPeroidTypeConflictWithContext | `16` | El elemento tiene un conflicto de tipo de período con el contexto. |
| ItemNumericNoUnit | `17` | El elemento es numérico y debe tener una unidad. |
| MonetaryItemNoSingleUnitMeasure | `18` | El elemento es de tipo monetario y debe tener una única medida de unidad. |
| MonetaryItemNoISO4217 | `19` | El elemento es de tipo monetario y debe tener una medida de unidad estilo Iso 4217. |
| ShareItemNoSingleUnitMeasure | `20` | El elemento es de tipo acción y debe tener una única medida de unidad. |
| ShareItemNoShareUnitMeasure | `21` | El elemento es de tipo acción y debe tener una medida de unidad xbrli:shares. |
| NillItemWithPrecisionOrDecimals | `22` | El elemento es nulo y no debe tener ni precisión ni decimales. |
| FractionItemWithPrecisionOrDecimals | `23` | El elemento es de tipo fracción y no debe tener ni precisión ni decimales. |
| NumericItemWithBothPrecisionAndDecimals | `24` | El elemento es de tipo numérico y no debe tener tanto precisión como decimales. |
| NumericItemWithoutPrecisionOrDecimals | `25` | El elemento es de tipo numérico y debe tener precisión o decimales. |
| NonNumericItemWithPrecisionOrDecimals | `26` | El elemento no es de tipo numérico y no debe tener ni precisión ni decimales. |
| FootnoteArcFromNotFound | `27` | El arco de nota al pie no puede encontrar desde Loc. |
| FootnoteArcToNotFound | `28` | El arco de nota al pie no puede encontrar la nota al pie de destino. |
| DefinitionArcFromNotFound | `29` | El arco de definición no puede encontrar desde Loc. |
| DefinitionArcToNotFound | `30` | El arco de definición no puede encontrar a Loc. |
| EssenceAliasDefinitionArcDifferentType | `31` | El arco de definición Essence-alias tiene tipos diferentes. |
| EssenceAliasDefinitionArcDifferentPeriodType | `32` | El arco de definición Essence-alias tiene periodTypes diferentes. |
| EssenceAliasDefinitionArcDifferentBalance | `33` | El arco de definición Essence-alias tiene balances diferentes. |
| CalculationArcFromNotFound | `34` | El arco de cálculo no puede encontrar desde Loc. |
| CalculationArcToNotFound | `35` | El arco de cálculo no puede encontrar a Loc. |
| CalculationArcZeroWeight | `36` | El arco de cálculo tiene peso cero. |
| CalculationArcSummationItemNonNumeric | `37` | El arco de cálculo del elemento de suma tiene un concepto no numérico. |
| CalculationArcIllegalBalancecWeight | `38` | El arco de cálculo del elemento de suma tiene un concepto no numérico. |
| LabelArcFromNotFound | `39` | No se puede encontrar el arco de etiqueta desde Loc. |
| LabelArcToNotFound | `40` | No se puede encontrar el arco de etiqueta hasta Label. |
| PresentationArcFromNotFound | `41` | No se puede encontrar el arco de presentación desde Loc. |
| PresentationArcToNotFound | `42` | No se puede encontrar el arco de presentación hasta Loc. |
| PresentationArcPreferredLabelNotFound | `43` | No se puede encontrar el arco de presentación preferredLabel. |
| ReferenceArcFromNotFound | `44` | No se puede encontrar el arco de referencia desde Loc. |
| ReferenceArcToNotFound | `45` | No se puede encontrar el arco de referencia hasta Reference. |
| InlineFactMissContext | `46` | Inline Fact no puede encontrar el contexto. |
| InlineFactMissUnit | `47` | Inline Fact no puede encontrar la unidad. |
| InlineDuplicatedId | `48` | El documento Inline Xbrl tiene un id duplicado. |
| InlineRelationshipMissFromRef | `49` | Inline relationship no puede encontrar el ref de origen. |
| InlineRelationshipMissToRef | `50` | Inline relationship no puede encontrar el ref de destino. |
| InlineRelationshipIllegalFromRef | `51` | Inline relationship tiene un ref de origen ilegal. |
| InlineRelationshipIllegalToRef | `52` | Inline relationship tiene un ref de destino ilegal. |
| InlineContinuationNotMatch | `53` | Inline Continuation tiene una coincidencia de destino ilegal. |
| InlineFootnoteNotlang | `54` | Inline Footnote no tiene idioma. |
| InlineFractionIllegalChildElement | `55` | Inline Fraction tiene un elemento hijo ilegal. |
| InlineFractionIllegalAttrbuites | `56` | Inline Fraction tiene atributos ilegales. |
| InlineFractionIllegalAncestor | `57` | Inline Fraction tiene un ancestro ilegal. |
| InlineFractionTermNegative | `58` | Inline Fraction tiene el término negativo. |
| InlineHeaderIllegalAncestor | `59` | Inline Fraction tiene una etiqueta ilegal. |
| InlineHeaderDisplayNone | `60` | El nodo div padre del encabezado Inline no tiene el estilo "display:none". |
| InlineHeaderIllegalChildElement | `61` | El encabezado Inline tiene más de un elemento "hidden" o más de un elemento "resources". |
| InlineNonFractionIllegalAncestor | `62` | Inline nonFraction tiene un ancestro ilegal. |
| InlineNonFractionIllegalChildElement | `63` | Inline nonFraction tiene un elemento hijo ilegal. |
| InlineNonFractionIllegalProperties | `64` | Inline nonFraction tiene propiedades ilegales. |
| InlineNonFractionTermNegative | `65` | Inline nonFraction tiene término negativo. |
| InlineTupleIllegalChildElement | `66` | Inline tuple tiene un elemento ilegal. |
| InlineContinuationNoId | `67` | El elemento ix:continuation DEBE tener un atributo id.. |
| InlineContinuationIllegalAncestor | `68` | El elemento ix:continuation NO DEBE ser descendiente de un elemento ix:hidden. |
| InlineExcludeIllegalAncestor | `69` | El elemento ix:exclude DEBE ser descendiente de al menos un elemento ix:continuation, ix:footnote o ix:nonNumeric. |

### Ver también

* namespace [Aspose.Finance.Xbrl.Validator](../../aspose.finance.xbrl.validator)
* assembly [Aspose.Finance](../../)

<!-- NO EDITAR: generado por xmldocmd para Aspose.Finance.dll -->
