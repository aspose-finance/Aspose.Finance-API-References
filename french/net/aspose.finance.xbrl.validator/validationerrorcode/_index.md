---
title: "ValidationErrorCode"
second_title: "Référence de l'API Aspose.Finance pour .NET"
description: "Énumération des codes d'erreur de validation."
type: docs
weight: 8210
url: /fr/net/aspose.finance.xbrl.validator/validationerrorcode/
---
## ValidationErrorCode enumeration

Énumération des codes d'erreur de validation.

```csharp
public enum ValidationErrorCode
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| SchemaRefNoTypeSimple | `0` | Le type SchemaRef DOIT apparaître et DOIT avoir le contenu fixe "simple". |
| SchemaRefNoHref | `1` | SchemaRef DOIT avoir un attribut href. |
| ContextNoId | `2` | L'identifiant du contexte DOIT inclure l'attribut id. |
| ContextNoEntity | `3` | L'élément entity est un contenu requis de l'élément context. |
| ContextEntityNoIdentifier | `4` | L'élément entity DOIT contenir un élément identifier |
| ContextPeriodNoStartTime | `5` | Le type de période du contexte est durée, mais il n'a pas de date de début. |
| ContextPeriodNoEndTime | `6` | Le type de période du contexte est durée, mais il n'a pas de date de fin. |
| ContextPeriodStartAfterEnd | `7` | Le type de période du contexte est durée, mais la date de fin est antérieure à la date de début. |
| ContextInstantNoTime | `8` | Le type de période du contexte est instantané, mais il n'a pas de date instantanée. |
| ContextScenarioXbrlNamespace | `9` | Le scénario de contexte ne peut pas contenir de nœud d'espace de noms xbrl. |
| ContextScenarioXbrlSubstitutionGroup | `10` | Le scénario de contexte ne peut pas contenir d'élément dans le groupe de substitution des éléments définis dans l'espace de noms xbrl. |
| ContextScenarioEmpty | `11` | Le scénario de contexte ne peut pas être vide" |
| ContextSegmentXbrlNamespace | `12` | Le segment de contexte ne peut pas contenir de nœud d'espace de noms xbrl. |
| ContextSegmentXbrlSubstitutionGroup | `13` | Le segment de contexte ne peut pas contenir d'élément dans le groupe de substitution pour les éléments définis dans l'espace de noms xbrl. |
| ContextSegmentEmpty | `14` | Le segment de contexte ne peut pas être vide |
| ItemNoContext | `15` | L'élément doit avoir un contexte. |
| ItemPeroidTypeConflictWithContext | `16` | L'élément a un conflit de type de période avec le contexte. |
| ItemNumericNoUnit | `17` | L'élément est numérique et doit avoir une unité. |
| MonetaryItemNoSingleUnitMeasure | `18` | L'élément est de type monétaire et doit avoir une mesure d'unité unique. |
| MonetaryItemNoISO4217 | `19` | L'élément est de type monétaire et doit avoir une mesure d'unité de style Iso 4217. |
| ShareItemNoSingleUnitMeasure | `20` | L'élément est de type action et doit avoir une mesure d'unité unique. |
| ShareItemNoShareUnitMeasure | `21` | L'élément est de type action et doit avoir une mesure d'unité xbrli:shares. |
| NillItemWithPrecisionOrDecimals | `22` | L'élément est nul et ne doit pas avoir de précision ni de décimales. |
| FractionItemWithPrecisionOrDecimals | `23` | L'élément est de type fraction et ne doit pas avoir de précision ni de décimales. |
| NumericItemWithBothPrecisionAndDecimals | `24` | L'élément est de type numérique et ne doit pas avoir à la fois précision et décimales. |
| NumericItemWithoutPrecisionOrDecimals | `25` | L'élément est de type numérique et doit avoir soit précision, soit décimales. |
| NonNumericItemWithPrecisionOrDecimals | `26` | L'élément n'est pas de type numérique et ne doit pas avoir de précision ni de décimales. |
| FootnoteArcFromNotFound | `27` | L'arc de note de bas de page ne peut pas trouver le Loc d'origine. |
| FootnoteArcToNotFound | `28` | L'arc de note de bas de page ne peut pas trouver la note de bas de page cible. |
| DefinitionArcFromNotFound | `29` | L'arc de définition ne peut pas trouver le Loc d'origine. |
| DefinitionArcToNotFound | `30` | L'arc de définition ne peut pas trouver le Loc cible. |
| EssenceAliasDefinitionArcDifferentType | `31` | L'arc de définition Essence-alias a des types différents. |
| EssenceAliasDefinitionArcDifferentPeriodType | `32` | L'arc de définition Essence-alias a des periodTypes différents. |
| EssenceAliasDefinitionArcDifferentBalance | `33` | L'arc de définition Essence-alias a des balances différentes. |
| CalculationArcFromNotFound | `34` | L'arc de calcul ne peut pas trouver le Loc d'origine. |
| CalculationArcToNotFound | `35` | L'arc de calcul ne peut pas trouver le Loc cible. |
| CalculationArcZeroWeight | `36` | L'arc de calcul a un poids nul. |
| CalculationArcSummationItemNonNumeric | `37` | L'arc de calcul de l'élément de sommation a un concept non numérique. |
| CalculationArcIllegalBalancecWeight | `38` | L'arc de calcul de l'élément de sommation a un concept non numérique. |
| LabelArcFromNotFound | `39` | L'arc Label ne peut pas être trouvé depuis Loc. |
| LabelArcToNotFound | `40` | L'arc Label ne peut pas être trouvé vers Label. |
| PresentationArcFromNotFound | `41` | L'arc Presentation ne peut pas être trouvé depuis Loc. |
| PresentationArcToNotFound | `42` | L'arc Presentation ne peut pas être trouvé vers Loc. |
| PresentationArcPreferredLabelNotFound | `43` | L'arc Presentation ne peut pas trouver preferredLabel. |
| ReferenceArcFromNotFound | `44` | L'arc Reference ne peut pas être trouvé depuis Loc. |
| ReferenceArcToNotFound | `45` | L'arc Reference ne peut pas être trouvé vers Reference. |
| InlineFactMissContext | `46` | Inline Fact ne peut pas trouver le contexte. |
| InlineFactMissUnit | `47` | Inline Fact ne peut pas trouver l'unité. |
| InlineDuplicatedId | `48` | Inline Xbrl document a un identifiant dupliqué. |
| InlineRelationshipMissFromRef | `49` | Inline relationship ne peut pas être trouvé depuis ref. |
| InlineRelationshipMissToRef | `50` | Inline relationship ne peut pas être trouvé vers ref. |
| InlineRelationshipIllegalFromRef | `51` | Inline relationship a un from ref illégal. |
| InlineRelationshipIllegalToRef | `52` | Inline relationship a un to ref illégal. |
| InlineContinuationNotMatch | `53` | Inline Continuation a un to match illégal. |
| InlineFootnoteNotlang | `54` | Inline Footnote n'a pas de langue. |
| InlineFractionIllegalChildElement | `55` | Inline Fraction a un childelement illégal. |
| InlineFractionIllegalAttrbuites | `56` | Inline Fraction a des attrbuites illégaux. |
| InlineFractionIllegalAncestor | `57` | Inline Fraction a un Ancestor illégal. |
| InlineFractionTermNegative | `58` | Inline Fraction a Term Negative. |
| InlineHeaderIllegalAncestor | `59` | Inline Fraction a un tag illégal. |
| InlineHeaderDisplayNone | `60` | Inline header father div node n'a pas le style "display:none". |
| InlineHeaderIllegalChildElement | `61` | Inline header possède plus d'un élément "hidden" ou plus d'un élément "resources". |
| InlineNonFractionIllegalAncestor | `62` | Inline nonFraction a un Ancestor illégal. |
| InlineNonFractionIllegalChildElement | `63` | Inline nonFraction a un Child Elemnt illégal. |
| InlineNonFractionIllegalProperties | `64` | Inline nonFraction a des propriétés illégales. |
| InlineNonFractionTermNegative | `65` | Inline nonFraction a un terme négatif. |
| InlineTupleIllegalChildElement | `66` | Inline tuple a un élément illégal. |
| InlineContinuationNoId | `67` | L'élément ix:continuation DOIT avoir un attribut id.. |
| InlineContinuationIllegalAncestor | `68` | L'élément ix:continuation NE DOIT PAS être un descendant d'un élément ix:hidden. |
| InlineExcludeIllegalAncestor | `69` | L'élément ix:exclude DOIT être un descendant d'au moins un élément ix:continuation, ix:footnote ou ix:nonNumeric. |

### Voir aussi

* namespace [Aspose.Finance.Xbrl.Validator](../../aspose.finance.xbrl.validator)
* assembly [Aspose.Finance](../../)

<!-- NE PAS MODIFIER : généré par xmldocmd pour Aspose.Finance.dll -->
