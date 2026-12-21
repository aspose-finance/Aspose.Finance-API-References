---
title: "ValidationErrorCode"
second_title: "Riferimento API Aspose.Finance per .NET"
description: "Enum dei codici di errore di convalida."
type: docs
weight: 8210
url: /it/net/aspose.finance.xbrl.validator/validationerrorcode/
---
## ValidationErrorCode enumeration

Enum dei codici di errore di convalida.

```csharp
public enum ValidationErrorCode
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| SchemaRefNoTypeSimple | `0` | Il tipo SchemaRef DEVE comparire e DEVE avere il contenuto fisso "simple". |
| SchemaRefNoHref | `1` | SchemaRef DEVE avere un attributo href. |
| ContextNoId | `2` | L'id del contesto DEVE includere l'attributo id. |
| ContextNoEntity | `3` | L'elemento entity è contenuto richiesto dell'elemento context. |
| ContextEntityNoIdentifier | `4` | L'elemento entity DEVE contenere un elemento identifier. |
| ContextPeriodNoStartTime | `5` | Il tipo di periodo del contesto è durata, ma non ha una data di inizio. |
| ContextPeriodNoEndTime | `6` | Il tipo di periodo del contesto è durata, ma non ha una data di fine. |
| ContextPeriodStartAfterEnd | `7` | Il tipo di periodo del contesto è durata, ma la data di fine è precedente alla data di inizio. |
| ContextInstantNoTime | `8` | Il tipo di periodo del contesto è istante, ma non ha una data di istante. |
| ContextScenarioXbrlNamespace | `9` | Lo scenario del contesto non può avere un nodo di namespace xbrl. |
| ContextScenarioXbrlSubstitutionGroup | `10` | Lo scenario del contesto non può avere un elemento nel gruppo di sostituzione per gli elementi definiti nel namespace xbrl. |
| ContextScenarioEmpty | `11` | Lo scenario del contesto non può essere vuoto\" |
| ContextSegmentXbrlNamespace | `12` | Il segmento del contesto non può avere un nodo di namespace xbrl. |
| ContextSegmentXbrlSubstitutionGroup | `13` | Il segmento di contesto non può contenere elementi nel gruppo di sostituzione per gli elementi definiti nello spazio dei nomi xbrl. |
| ContextSegmentEmpty | `14` | Il segmento di contesto non può essere vuoto. |
| ItemNoContext | `15` | L'elemento deve avere un contesto. |
| ItemPeroidTypeConflictWithContext | `16` | L'elemento ha un conflitto di tipo periodo con il contesto. |
| ItemNumericNoUnit | `17` | L'elemento è numerico e deve avere un'unità. |
| MonetaryItemNoSingleUnitMeasure | `18` | L'elemento è di tipo monetario e deve avere una singola unità di misura. |
| MonetaryItemNoISO4217 | `19` | L'elemento è di tipo monetario e deve avere un'unità di misura in stile Iso 4217. |
| ShareItemNoSingleUnitMeasure | `20` | L'elemento è di tipo quota e deve avere una singola unità di misura. |
| ShareItemNoShareUnitMeasure | `21` | L'elemento è di tipo quota e deve avere un'unità di misura xbrli:shares. |
| NillItemWithPrecisionOrDecimals | `22` | L'elemento è nullo e non deve avere né precisione né decimali. |
| FractionItemWithPrecisionOrDecimals | `23` | L'elemento è di tipo frazione e non deve avere né precisione né decimali. |
| NumericItemWithBothPrecisionAndDecimals | `24` | L'elemento è di tipo numerico e non deve avere sia precisione che decimali. |
| NumericItemWithoutPrecisionOrDecimals | `25` | L'elemento è di tipo numerico e deve avere o precisione o decimali. |
| NonNumericItemWithPrecisionOrDecimals | `26` | L'elemento non è di tipo numerico e non deve avere né precisione né decimali. |
| FootnoteArcFromNotFound | `27` | L'arco della nota a piè di pagina non può trovare da Loc. |
| FootnoteArcToNotFound | `28` | L'arco della nota a piè di pagina non può trovare la nota di destinazione. |
| DefinitionArcFromNotFound | `29` | L'arco di definizione non può trovare da Loc. |
| DefinitionArcToNotFound | `30` | L'arco di definizione non può trovare la destinazione a Loc. |
| EssenceAliasDefinitionArcDifferentType | `31` | L'arco di definizione Essence-alias ha tipi diversi. |
| EssenceAliasDefinitionArcDifferentPeriodType | `32` | L'arco di definizione Essence-alias ha periodTypes diversi. |
| EssenceAliasDefinitionArcDifferentBalance | `33` | L'arco di definizione Essence-alias ha bilanci diversi. |
| CalculationArcFromNotFound | `34` | L'arco di calcolo non può trovare da Loc. |
| CalculationArcToNotFound | `35` | L'arco di calcolo non può trovare la destinazione a Loc. |
| CalculationArcZeroWeight | `36` | L'arco di calcolo ha peso zero. |
| CalculationArcSummationItemNonNumeric | `37` | L'arco di calcolo dell'elemento di somma ha un concetto non numerico. |
| CalculationArcIllegalBalancecWeight | `38` | L'arco di calcolo dell'elemento di somma ha un concetto non numerico. |
| LabelArcFromNotFound | `39` | L'arco Label non riesce a trovare da Loc. |
| LabelArcToNotFound | `40` | L'arco Label non riesce a trovare a Label. |
| PresentationArcFromNotFound | `41` | L'arco Presentation non riesce a trovare da Loc. |
| PresentationArcToNotFound | `42` | L'arco Presentation non riesce a trovare a Loc. |
| PresentationArcPreferredLabelNotFound | `43` | L'arco Presentation non riesce a trovare preferredLabel. |
| ReferenceArcFromNotFound | `44` | L'arco Reference non riesce a trovare da Loc. |
| ReferenceArcToNotFound | `45` | L'arco Reference non riesce a trovare a Reference. |
| InlineFactMissContext | `46` | Il Fact Inline non riesce a trovare il contesto. |
| InlineFactMissUnit | `47` | Il Fact Inline non riesce a trovare l'unità. |
| InlineDuplicatedId | `48` | Il documento Xbrl Inline ha un id duplicato. |
| InlineRelationshipMissFromRef | `49` | La relazione Inline non riesce a trovare da ref. |
| InlineRelationshipMissToRef | `50` | La relazione Inline non riesce a trovare a ref. |
| InlineRelationshipIllegalFromRef | `51` | La relazione Inline ha un ref da non valido. |
| InlineRelationshipIllegalToRef | `52` | La relazione Inline ha un ref a non valido. |
| InlineContinuationNotMatch | `53` | La Continuazione Inline ha un match a non valido. |
| InlineFootnoteNotlang | `54` | La nota a piè di pagina Inline non ha lingua. |
| InlineFractionIllegalChildElement | `55` | La frazione Inline ha un elemento figlio non valido. |
| InlineFractionIllegalAttrbuites | `56` | La frazione Inline ha attributi non validi. |
| InlineFractionIllegalAncestor | `57` | La frazione Inline ha un antenato non valido. |
| InlineFractionTermNegative | `58` | La frazione Inline ha un termine negativo. |
| InlineHeaderIllegalAncestor | `59` | La frazione Inline ha un tag non valido. |
| InlineHeaderDisplayNone | `60` | Il nodo div padre dell'header Inline non ha lo stile "display:none". |
| InlineHeaderIllegalChildElement | `61` | L'header Inline ha più di un elemento "hidden" o più di un elemento "resources". |
| InlineNonFractionIllegalAncestor | `62` | Il nonFraction Inline ha un antenato non valido. |
| InlineNonFractionIllegalChildElement | `63` | Il nonFraction Inline ha un elemento figlio non valido. |
| InlineNonFractionIllegalProperties | `64` | Inline nonFraction ha proprietà illegali. |
| InlineNonFractionTermNegative | `65` | Inline nonFraction ha termine negativo. |
| InlineTupleIllegalChildElement | `66` | Inline tuple ha un elemento illegale. |
| InlineContinuationNoId | `67` | L'elemento ix:continuation DEVE avere un attributo id.. |
| InlineContinuationIllegalAncestor | `68` | L'elemento ix:continuation NON DEVE essere discendente di un elemento ix:hidden. |
| InlineExcludeIllegalAncestor | `69` | L'elemento ix:exclude DEVE essere discendente di almeno un elemento ix:continuation, ix:footnote o ix:nonNumeric. |

### Vedi anche

* namespace [Aspose.Finance.Xbrl.Validator](../../aspose.finance.xbrl.validator)
* assembly [Aspose.Finance](../../)

<!-- NON MODIFICARE: generato da xmldocmd per Aspose.Finance.dll -->
