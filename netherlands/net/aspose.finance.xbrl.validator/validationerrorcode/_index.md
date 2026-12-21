---
title: "ValidationErrorCode"
second_title: "Aspose.Finance voor .NET API-referentie"
description: "Enumeratie van validatiefoutcodes."
type: docs
weight: 8210
url: /nl/net/aspose.finance.xbrl.validator/validationerrorcode/
---
## ValidationErrorCode enumeration

Enumeratie van validatiefoutcodes.

```csharp
public enum ValidationErrorCode
```

### Values

| Naam | Value | Beschrijving |
| --- | --- | --- |
| SchemaRefNoTypeSimple | `0` | SchemaRef‑type MOET voorkomen en MOET de vaste inhoud "simple" hebben. |
| SchemaRefNoHref | `1` | SchemaRef MOET een href‑attribuut hebben. |
| ContextNoId | `2` | Context‑id MOET het id‑attribuut bevatten. |
| ContextNoEntity | `3` | Het entity‑element is verplichte inhoud van het context‑element. |
| ContextEntityNoIdentifier | `4` | Het entity‑element MOET een identifier‑element bevatten |
| ContextPeriodNoStartTime | `5` | Context‑peroid‑type is duur, maar heeft geen startdatum. |
| ContextPeriodNoEndTime | `6` | Context‑peroid‑type is duur, maar heeft geen einddatum. |
| ContextPeriodStartAfterEnd | `7` | Context‑peroid‑type is duur, maar einddatum is vóór startdatum. |
| ContextInstantNoTime | `8` | Context‑peroid‑type is instant, maar heeft geen instant‑datum. |
| ContextScenarioXbrlNamespace | `9` | Context‑scenario mag geen xbrl‑namespace‑knooppunt hebben. |
| ContextScenarioXbrlSubstitutionGroup | `10` | Context‑scenario mag geen element hebben in de substitutiegroep voor elementen die zijn gedefinieerd in de xbrl‑namespace. |
| ContextScenarioEmpty | `11` | Context‑scenario mag niet leeg zijn" |
| ContextSegmentXbrlNamespace | `12` | Context‑segment mag geen xbrl‑namespace‑knooppunt hebben. |
| ContextSegmentXbrlSubstitutionGroup | `13` | Contextsegment mag geen element in de substitutiegroep hebben voor elementen die zijn gedefinieerd in de xbrl-namespace. |
| ContextSegmentEmpty | `14` | Contextsegment mag niet leeg zijn. |
| ItemNoContext | `15` | Item moet een context hebben. |
| ItemPeroidTypeConflictWithContext | `16` | Item heeft een periode-typeconflict met de context. |
| ItemNumericNoUnit | `17` | Item is numeriek en moet een eenheid hebben. |
| MonetaryItemNoSingleUnitMeasure | `18` | Item is van monetair type en moet een enkele eenheidsmaat hebben. |
| MonetaryItemNoISO4217 | `19` | Item is van monetair type en moet een eenheidsmaat in Iso 4217-stijl hebben. |
| ShareItemNoSingleUnitMeasure | `20` | Item is van aandeeltype en moet een enkele eenheidsmaat hebben. |
| ShareItemNoShareUnitMeasure | `21` | Item is van aandeeltype en moet een xbrli:shares eenheidsmaat hebben. |
| NillItemWithPrecisionOrDecimals | `22` | Item is nil en mag geen precisie of decimalen hebben. |
| FractionItemWithPrecisionOrDecimals | `23` | Item is van breuktype en mag geen precisie of decimalen hebben. |
| NumericItemWithBothPrecisionAndDecimals | `24` | Item is van numeriek type en mag niet zowel precisie als decimalen hebben. |
| NumericItemWithoutPrecisionOrDecimals | `25` | Item is van numeriek type en moet of precisie of decimalen hebben. |
| NonNumericItemWithPrecisionOrDecimals | `26` | Item is geen numeriek type en mag geen precisie of decimalen hebben. |
| FootnoteArcFromNotFound | `27` | Voetnootboog kan niet vinden vanaf Loc. |
| FootnoteArcToNotFound | `28` | Voetnootboog kan geen doelvoetnoot vinden. |
| DefinitionArcFromNotFound | `29` | Definitieboog kan niet vinden vanaf Loc. |
| DefinitionArcToNotFound | `30` | Definitieboog kan geen doel-Loc vinden. |
| EssenceAliasDefinitionArcDifferentType | `31` | Essence-alias definitieboog heeft verschillende types. |
| EssenceAliasDefinitionArcDifferentPeriodType | `32` | Essence-alias definitieboog heeft verschillende periodTypes. |
| EssenceAliasDefinitionArcDifferentBalance | `33` | Essence-alias definitieboog heeft verschillende balances. |
| CalculationArcFromNotFound | `34` | Berekeningsboog kan niet vinden vanaf Loc. |
| CalculationArcToNotFound | `35` | Berekeningsboog kan geen doel-Loc vinden. |
| CalculationArcZeroWeight | `36` | Berekeningsboog heeft een gewicht van nul. |
| CalculationArcSummationItemNonNumeric | `37` | Somitem berekeningsboog heeft een niet-numeriek concept. |
| CalculationArcIllegalBalancecWeight | `38` | Somitem berekeningsboog heeft een niet-numeriek concept. |
| LabelArcFromNotFound | `39` | Label arc kan niet vinden vanaf Loc. |
| LabelArcToNotFound | `40` | Label arc kan niet vinden naar Label. |
| PresentationArcFromNotFound | `41` | Presentatie arc kan niet vinden vanaf Loc. |
| PresentationArcToNotFound | `42` | Presentatie arc kan niet vinden naar Loc. |
| PresentationArcPreferredLabelNotFound | `43` | Presentatie arc kan niet vinden preferredLabel. |
| ReferenceArcFromNotFound | `44` | Referentie arc kan niet vinden vanaf Loc. |
| ReferenceArcToNotFound | `45` | Referentie arc kan niet vinden naar Referentie. |
| InlineFactMissContext | `46` | Inline Fact kan niet vinden context. |
| InlineFactMissUnit | `47` | Inline Fact kan niet vinden eenheid. |
| InlineDuplicatedId | `48` | Inline Xbrl document heeft een gedupliceerde id. |
| InlineRelationshipMissFromRef | `49` | Inline relationship kan niet vinden vanaf ref. |
| InlineRelationshipMissToRef | `50` | Inline relationship kan niet vinden naar ref. |
| InlineRelationshipIllegalFromRef | `51` | Inline relationship heeft illegale vanaf ref. |
| InlineRelationshipIllegalToRef | `52` | Inline relationship heeft illegale naar ref. |
| InlineContinuationNotMatch | `53` | Inline Continuation heeft illegale naar match. |
| InlineFootnoteNotlang | `54` | Inline Footnote heeft geen taal. |
| InlineFractionIllegalChildElement | `55` | Inline Fraction heeft illegaal kindelement. |
| InlineFractionIllegalAttrbuites | `56` | Inline Fraction heeft illegale attributen. |
| InlineFractionIllegalAncestor | `57` | Inline Fraction heeft illegale voorouder. |
| InlineFractionTermNegative | `58` | Inline Fraction heeft Term Negatief. |
| InlineHeaderIllegalAncestor | `59` | Inline Fraction heeft illegale tag. |
| InlineHeaderDisplayNone | `60` | Inline header vader div node heeft geen stijl "display:none". |
| InlineHeaderIllegalChildElement | `61` | Inline header heeft meer dan één "hidden" element of meer dan één "resources" element. |
| InlineNonFractionIllegalAncestor | `62` | Inline nonFraction heeft illegale voorouder. |
| InlineNonFractionIllegalChildElement | `63` | Inline nonFraction heeft illegale kindelement. |
| InlineNonFractionIllegalProperties | `64` | Inline nonFraction heeft illegale eigenschappen. |
| InlineNonFractionTermNegative | `65` | Inline nonFraction heeft negatieve term. |
| InlineTupleIllegalChildElement | `66` | Inline tuple heeft illegaal element. |
| InlineContinuationNoId | `67` | Het ix:continuation-element MOET een id-attribuut hebben.. |
| InlineContinuationIllegalAncestor | `68` | Het ix:continuation-element MOET NIET een afstammeling zijn van een ix:hidden-element. |
| InlineExcludeIllegalAncestor | `69` | Het ix:exclude-element MOET een afstammeling zijn van ten minste één ix:continuation-, ix:footnote- of ix:nonNumeric-element. |

### Zie ook

* namespace [Aspose.Finance.Xbrl.Validator](../../aspose.finance.xbrl.validator)
* assembly [Aspose.Finance](../../)

<!-- NIET BEWERKEN: gegenereerd door xmldocmd voor Aspose.Finance.dll -->
