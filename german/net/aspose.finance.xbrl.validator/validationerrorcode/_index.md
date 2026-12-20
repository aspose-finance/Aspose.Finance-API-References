---
title: "ValidationErrorCode"
second_title: "Aspose.Finance für .NET API-Referenz"
description: "Enum für Validierungs‑Fehlercodes."
type: docs
weight: 8210
url: /de/net/aspose.finance.xbrl.validator/validationerrorcode/
---
## ValidationErrorCode enumeration

Enum für Validierungs‑Fehlercodes.

```csharp
public enum ValidationErrorCode
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| SchemaRefNoTypeSimple | `0` | SchemaRef-Typ MUSS auftreten und MUSS den festen Inhalt \"simple\" haben. |
| SchemaRefNoHref | `1` | SchemaRef MUSS ein href-Attribut haben. |
| ContextNoId | `2` | Der Kontext‑ID MUSS das id-Attribut enthalten. |
| ContextNoEntity | `3` | Das Entity-Element ist erforderlicher Inhalt des Kontext-Elements. |
| ContextEntityNoIdentifier | `4` | Das Entity-Element MUSS ein Identifier-Element enthalten. |
| ContextPeriodNoStartTime | `5` | Der Kontext‑Periode‑Typ ist Dauer, hat aber kein Startdatum. |
| ContextPeriodNoEndTime | `6` | Der Kontext‑Periode‑Typ ist Dauer, hat aber kein Enddatum. |
| ContextPeriodStartAfterEnd | `7` | Der Kontext‑Periode‑Typ ist Dauer, aber das Enddatum liegt vor dem Startdatum. |
| ContextInstantNoTime | `8` | Der Kontext‑Periode‑Typ ist Instant, hat aber kein Instant‑Datum. |
| ContextScenarioXbrlNamespace | `9` | Kontextszenario darf keinen xbrl-Namespace-Knoten haben. |
| ContextScenarioXbrlSubstitutionGroup | `10` | Kontextszenario darf kein Element in der Substitutionsgruppe für im xbrl-Namespace definierte Elemente haben. |
| ContextScenarioEmpty | `11` | Kontextszenario darf nicht leer sein\" |
| ContextSegmentXbrlNamespace | `12` | Kontextsegment darf keinen xbrl-Namespace-Knoten haben. |
| ContextSegmentXbrlSubstitutionGroup | `13` | Kontextsegment darf kein Element in der Substitutionsgruppe für im xbrl-Namespace definierte Elemente haben. |
| ContextSegmentEmpty | `14` | Kontextsegment darf nicht leer sein |
| ItemNoContext | `15` | Element muss einen Kontext haben. |
| ItemPeroidTypeConflictWithContext | `16` | Element hat einen Periodentyp-Konflikt mit dem Kontext. |
| ItemNumericNoUnit | `17` | Element ist numerisch und muss eine Einheit haben. |
| MonetaryItemNoSingleUnitMeasure | `18` | Element ist vom Typ Geldwert und muss eine einzelne Einheit haben. |
| MonetaryItemNoISO4217 | `19` | Element ist vom Typ Geldwert und muss eine Einheit im Iso 4217-Stil haben. |
| ShareItemNoSingleUnitMeasure | `20` | Element ist vom Typ Anteil und muss eine einzelne Einheit haben. |
| ShareItemNoShareUnitMeasure | `21` | Element ist vom Typ Anteil und muss eine xbrli:shares-Einheit haben. |
| NillItemWithPrecisionOrDecimals | `22` | Element ist nil und darf weder Präzision noch Dezimalstellen haben. |
| FractionItemWithPrecisionOrDecimals | `23` | Element ist vom Typ Bruch und darf weder Präzision noch Dezimalstellen haben. |
| NumericItemWithBothPrecisionAndDecimals | `24` | Element ist vom Typ Numerisch und darf nicht sowohl Präzision als auch Dezimalstellen haben. |
| NumericItemWithoutPrecisionOrDecimals | `25` | Element ist vom Typ Numerisch und muss entweder Präzision oder Dezimalstellen haben. |
| NonNumericItemWithPrecisionOrDecimals | `26` | Element ist nicht vom Typ Numerisch und darf weder Präzision noch Dezimalstellen haben. |
| FootnoteArcFromNotFound | `27` | Fußnotenkante kann von Loc nicht gefunden werden. |
| FootnoteArcToNotFound | `28` | Fußnotenkante kann Fußnote nicht finden. |
| DefinitionArcFromNotFound | `29` | Definitionskante kann von Loc nicht gefunden werden. |
| DefinitionArcToNotFound | `30` | Definitionskante kann Loc nicht finden. |
| EssenceAliasDefinitionArcDifferentType | `31` | Essence-alias Definitionskante hat unterschiedliche Typen. |
| EssenceAliasDefinitionArcDifferentPeriodType | `32` | Essence-alias Definitionskante hat unterschiedliche Periodentypen. |
| EssenceAliasDefinitionArcDifferentBalance | `33` | Essence-alias Definitionskante hat unterschiedliche Salden. |
| CalculationArcFromNotFound | `34` | Der Berechnungsbogen kann nicht von Loc gefunden werden. |
| CalculationArcToNotFound | `35` | Der Berechnungsbogen kann nicht zu Loc gefunden werden. |
| CalculationArcZeroWeight | `36` | Der Berechnungsbogen hat ein Gewicht von Null. |
| CalculationArcSummationItemNonNumeric | `37` | Summen‑Item‑Berechnungsbogen hat ein nicht numerisches Konzept. |
| CalculationArcIllegalBalancecWeight | `38` | Summen‑Item‑Berechnungsbogen hat ein nicht numerisches Konzept. |
| LabelArcFromNotFound | `39` | Label‑Bogen kann nicht von Loc gefunden werden. |
| LabelArcToNotFound | `40` | Label‑Bogen kann nicht zu Label gefunden werden. |
| PresentationArcFromNotFound | `41` | Präsentationsbogen kann nicht von Loc gefunden werden. |
| PresentationArcToNotFound | `42` | Präsentationsbogen kann nicht zu Loc gefunden werden. |
| PresentationArcPreferredLabelNotFound | `43` | Präsentationsbogen kann preferredLabel nicht finden. |
| ReferenceArcFromNotFound | `44` | Referenzbogen kann nicht von Loc gefunden werden. |
| ReferenceArcToNotFound | `45` | Referenzbogen kann nicht zu Reference gefunden werden. |
| InlineFactMissContext | `46` | Inline‑Fakt kann keinen Kontext finden. |
| InlineFactMissUnit | `47` | Inline‑Fakt kann keine Einheit finden. |
| InlineDuplicatedId | `48` | Inline‑Xbrl‑Dokument hat duplizierte ID. |
| InlineRelationshipMissFromRef | `49` | Inline‑Beziehung kann nicht von ref gefunden werden. |
| InlineRelationshipMissToRef | `50` | Inline‑Beziehung kann nicht zu ref gefunden werden. |
| InlineRelationshipIllegalFromRef | `51` | Inline‑Beziehung hat illegalen von‑ref. |
| InlineRelationshipIllegalToRef | `52` | Inline‑Beziehung hat illegalen zu‑ref. |
| InlineContinuationNotMatch | `53` | Inline‑Fortsetzung hat illegale Übereinstimmung. |
| InlineFootnoteNotlang | `54` | Inline‑Fußnote hat keine Sprache. |
| InlineFractionIllegalChildElement | `55` | Inline‑Bruch hat illegales Kindelement. |
| InlineFractionIllegalAttrbuites | `56` | Inline‑Bruch hat illegale Attribute. |
| InlineFractionIllegalAncestor | `57` | Inline‑Bruch hat illegalen Vorfahren. |
| InlineFractionTermNegative | `58` | Inline‑Bruch hat negativen Term. |
| InlineHeaderIllegalAncestor | `59` | Inline‑Bruch hat illegales Tag. |
| InlineHeaderDisplayNone | `60` | Inline-Header-Vater-Div-Knoten hat keinen Stil von "display:none". |
| InlineHeaderIllegalChildElement | `61` | Inline-Header hat mehr als ein "hidden"-Element oder mehr als ein "resources"-Element. |
| InlineNonFractionIllegalAncestor | `62` | Inline nonFraction hat einen illegalen Vorfahren. |
| InlineNonFractionIllegalChildElement | `63` | Inline nonFraction hat ein illegales Child Elemnt. |
| InlineNonFractionIllegalProperties | `64` | Inline nonFraction hat illegale Eigenschaften. |
| InlineNonFractionTermNegative | `65` | Inline nonFraction hat Term Negativ. |
| InlineTupleIllegalChildElement | `66` | Inline-Tuple hat ein illegales Element. |
| InlineContinuationNoId | `67` | Das ix:continuation-Element MUSS ein id-Attribut haben.. |
| InlineContinuationIllegalAncestor | `68` | Das ix:continuation-Element DARF NICHT ein Nachkomme eines ix:hidden-Elements sein. |
| InlineExcludeIllegalAncestor | `69` | Das ix:exclude-Element MUSS ein Nachkomme von mindestens einem ix:continuation-, ix:footnote- oder ix:nonNumeric-Element sein. |

### Siehe auch

* namespace [Aspose.Finance.Xbrl.Validator](../../aspose.finance.xbrl.validator)
* assembly [Aspose.Finance](../../)

<!-- NICHT BEARBEITEN: generiert von xmldocmd für Aspose.Finance.dll -->
