---
title: "ValidationErrorCode"
second_title: "Aspose.Finance för .NET API-referens"
description: "Enum för felkoder för validering."
type: docs
weight: 8210
url: /sv/net/aspose.finance.xbrl.validator/validationerrorcode/
---
## ValidationErrorCode enumeration

Enum för felkoder för validering.

```csharp
public enum ValidationErrorCode
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| SchemaRefNoTypeSimple | `0` | SchemaRef-typen MÅSTE förekomma och MÅSTE ha det fasta innehållet "simple". |
| SchemaRefNoHref | `1` | SchemaRef MÅSTE ha ett href-attribut. |
| ContextNoId | `2` | Context-id MÅSTE inkludera id-attributet. |
| ContextNoEntity | `3` | Entity-elementet är obligatoriskt innehåll i context-elementet. |
| ContextEntityNoIdentifier | `4` | Entity-elementet MÅSTE innehålla ett identifierings‑element |
| ContextPeriodNoStartTime | `5` | Context-period-typ är varaktighet, men har inget startdatum. |
| ContextPeriodNoEndTime | `6` | Context-period-typ är varaktighet, men har inget slutdatum. |
| ContextPeriodStartAfterEnd | `7` | Context-period-typ är varaktighet, men slutdatumet är före startdatumet. |
| ContextInstantNoTime | `8` | Context-period-typ är ögonblick, men har inget ögonblicksdatum. |
| ContextScenarioXbrlNamespace | `9` | Context-scenariot kan inte ha en xbrl-namnrymdsnod. |
| ContextScenarioXbrlSubstitutionGroup | `10` | Context-scenariot kan inte ha ett element i substitutionsgruppen för element som definierats i xbrl-namnrymden. |
| ContextScenarioEmpty | `11` | Context scenario kan inte vara tomt" |
| ContextSegmentXbrlNamespace | `12` | Context segment kan inte ha xbrl-namnrymdnod. |
| ContextSegmentXbrlSubstitutionGroup | `13` | Context segment kan inte ha element i substitutionsgruppen för element som definierats i xbrl-namnrymden. |
| ContextSegmentEmpty | `14` | Context segment kan inte vara tomt |
| ItemNoContext | `15` | Item måste ha ett sammanhang. |
| ItemPeroidTypeConflictWithContext | `16` | Item har periodtypkonflikt med sammanhanget. |
| ItemNumericNoUnit | `17` | Item är numerisk och måste ha en enhet. |
| MonetaryItemNoSingleUnitMeasure | `18` | Item är av monetär typ och måste ha en enda enhetsmått. |
| MonetaryItemNoISO4217 | `19` | Item är av monetär typ och måste ha ett Iso 4217‑stil enhetsmått. |
| ShareItemNoSingleUnitMeasure | `20` | Item är av aktietyp och måste ha en enda enhetsmått. |
| ShareItemNoShareUnitMeasure | `21` | Item är av aktietyp och måste ha ett xbrli:shares‑enhetsmått. |
| NillItemWithPrecisionOrDecimals | `22` | Item är null och får inte ha vare sig precision eller decimaler. |
| FractionItemWithPrecisionOrDecimals | `23` | Item är av bråktalstyp och får inte ha vare sig precision eller decimaler. |
| NumericItemWithBothPrecisionAndDecimals | `24` | Item är av numerisk typ och får inte ha både precision och decimaler. |
| NumericItemWithoutPrecisionOrDecimals | `25` | Item är av numerisk typ och måste ha antingen precision eller decimaler. |
| NonNumericItemWithPrecisionOrDecimals | `26` | Item är inte av numerisk typ och får inte ha vare sig precision eller decimaler. |
| FootnoteArcFromNotFound | `27` | Fotnotbåge kan inte hitta från Loc. |
| FootnoteArcToNotFound | `28` | Fotnotbåge kan inte hitta till fotnoten. |
| DefinitionArcFromNotFound | `29` | Definitionsbåge kan inte hitta från Loc. |
| DefinitionArcToNotFound | `30` | Definitionsbåge kan inte hitta till Loc. |
| EssenceAliasDefinitionArcDifferentType | `31` | Essence-alias Definitionsbåge har olika typer. |
| EssenceAliasDefinitionArcDifferentPeriodType | `32` | Essence-alias Definitionsbåge har olika periodtyper. |
| EssenceAliasDefinitionArcDifferentBalance | `33` | Essence-alias Definitionsbåge har olika saldon. |
| CalculationArcFromNotFound | `34` | Beräkningsbåge kan inte hitta från Loc. |
| CalculationArcToNotFound | `35` | Beräkningsbåge kan inte hitta till Loc. |
| CalculationArcZeroWeight | `36` | Beräkningsbåge har noll vikt. |
| CalculationArcSummationItemNonNumeric | `37` | Summationsobjektets beräkningsbåge har icke-numeriskt koncept. |
| CalculationArcIllegalBalancecWeight | `38` | Summationsobjektets beräkningsbåge har icke-numeriskt koncept. |
| LabelArcFromNotFound | `39` | Etikettbåge kan inte hitta från Loc. |
| LabelArcToNotFound | `40` | Etikettbåge kan inte hitta till Etikett. |
| PresentationArcFromNotFound | `41` | Presentationsbåge kan inte hitta från Loc. |
| PresentationArcToNotFound | `42` | Presentationsbåge kan inte hitta till Loc. |
| PresentationArcPreferredLabelNotFound | `43` | Presentationsbåge kan inte hitta preferredLabel. |
| ReferenceArcFromNotFound | `44` | Referensbåge kan inte hitta från Loc. |
| ReferenceArcToNotFound | `45` | Referensbåge kan inte hitta till Referens. |
| InlineFactMissContext | `46` | Inline Fact kan inte hitta kontext. |
| InlineFactMissUnit | `47` | Inline Fact kan inte hitta enhet. |
| InlineDuplicatedId | `48` | Inline Xbrl-dokument har duplicerat id. |
| InlineRelationshipMissFromRef | `49` | Inline-förhållande kan inte hitta från ref. |
| InlineRelationshipMissToRef | `50` | Inline-förhållande kan inte hitta till ref. |
| InlineRelationshipIllegalFromRef | `51` | Inline-förhållande har ogiltig från ref. |
| InlineRelationshipIllegalToRef | `52` | Inline-förhållande har ogiltig till ref. |
| InlineContinuationNotMatch | `53` | Inline Continuation har ogiltig matchning. |
| InlineFootnoteNotlang | `54` | Inline Footnote har inget språk. |
| InlineFractionIllegalChildElement | `55` | Inline Fraction har ogiltigt barn-element. |
| InlineFractionIllegalAttrbuites | `56` | Inline Fraction har ogiltiga attribut. |
| InlineFractionIllegalAncestor | `57` | Inline Fraction har ogiltig förfader. |
| InlineFractionTermNegative | `58` | Inline Fraction har negativ term. |
| InlineHeaderIllegalAncestor | `59` | Inline Fraction har ogiltig tagg. |
| InlineHeaderDisplayNone | `60` | Inline header-fader div-nod har ingen stil av "display:none". |
| InlineHeaderIllegalChildElement | `61` | Inline header har mer än ett "hidden"-element eller mer än ett "resources"-element. |
| InlineNonFractionIllegalAncestor | `62` | Inline nonFraction har olaglig förfader. |
| InlineNonFractionIllegalChildElement | `63` | Inline nonFraction har olagligt barn Elemnt. |
| InlineNonFractionIllegalProperties | `64` | Inline nonFraction har olagliga egenskaper. |
| InlineNonFractionTermNegative | `65` | Inline nonFraction har negativ term. |
| InlineTupleIllegalChildElement | `66` | Inline tuple har olagligt element. |
| InlineContinuationNoId | `67` | ix:continuation-elementet MÅSTE ha ett id-attribut.. |
| InlineContinuationIllegalAncestor | `68` | ix:continuation-elementet FÅR INTE vara en ättling till ett ix:hidden-element. |
| InlineExcludeIllegalAncestor | `69` | ix:exclude-elementet MÅSTE vara en ättling till minst ett ix:continuation-, ix:footnote- eller ix:nonNumeric-element. |

### Se även

* namespace [Aspose.Finance.Xbrl.Validator](../../aspose.finance.xbrl.validator)
* assembly [Aspose.Finance](../../)

<!-- FÅ INTE REDIGERA: genererad av xmldocmd för Aspose.Finance.dll -->
