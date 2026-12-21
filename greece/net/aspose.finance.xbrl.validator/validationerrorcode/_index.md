---
title: "ValidationErrorCode"
second_title: "Aspose.Finance για .NET API Αναφορά"
description: "Enum κωδικών σφαλμάτων επικύρωσης."
type: docs
weight: 8210
url: /el/net/aspose.finance.xbrl.validator/validationerrorcode/
---
## ValidationErrorCode enumeration

Enum κωδικών σφαλμάτων επικύρωσης.

```csharp
public enum ValidationErrorCode
```

### Values

| Όνομα | Value | Περιγραφή |
| --- | --- | --- |
| SchemaRefNoTypeSimple | `0` | Ο τύπος SchemaRef ΠΡΕΠΕΙ να εμφανίζεται και ΠΡΕΠΕΙ να έχει το σταθερό περιεχόμενο "simple". |
| SchemaRefNoHref | `1` | Το SchemaRef ΠΡΕΠΕΙ να έχει ένα χαρακτηριστικό href. |
| ContextNoId | `2` | Το αναγνωριστικό Context ΠΡΕΠΕΙ να περιλαμβάνει το χαρακτηριστικό id. |
| ContextNoEntity | `3` | Το στοιχείο entity είναι απαιτούμενο περιεχόμενο του στοιχείου context. |
| ContextEntityNoIdentifier | `4` | Το στοιχείο entity ΠΡΕΠΕΙ να περιέχει ένα στοιχείο identifier |
| ContextPeriodNoStartTime | `5` | Context peroid type είναι duration, αλλά δεν έχει ημερομηνία έναρξης. |
| ContextPeriodNoEndTime | `6` | Context peroid type είναι duration, αλλά δεν έχει ημερομηνία λήξης. |
| ContextPeriodStartAfterEnd | `7` | Context peroid type είναι duration, αλλά η ημερομηνία λήξης είναι πριν από την ημερομηνία έναρξης. |
| ContextInstantNoTime | `8` | Context peroid type είναι instant, αλλά δεν έχει ημερομηνία instant. |
| ContextScenarioXbrlNamespace | `9` | Το σενάριο Context δεν μπορεί να έχει κόμβο χώρου ονομάτων xbrl. |
| ContextScenarioXbrlSubstitutionGroup | `10` | Το σενάριο Context δεν μπορεί να έχει στοιχείο στην ομάδα αντικατάστασης για στοιχεία που ορίζονται στον χώρο ονομάτων xbrl. |
| ContextScenarioEmpty | `11` | Το σενάριο Context δεν μπορεί να είναι κενό" |
| ContextSegmentXbrlNamespace | `12` | Το τμήμα Context δεν μπορεί να έχει κόμβο χώρου ονομάτων xbrl. |
| ContextSegmentXbrlSubstitutionGroup | `13` | Το τμήμα Context δεν μπορεί να έχει στοιχείο στην ομάδα υποκατάστασης για στοιχεία που ορίζονται στον χώρο ονομάτων xbrl. |
| ContextSegmentEmpty | `14` | Το τμήμα Context δεν μπορεί να είναι κενό. |
| ItemNoContext | `15` | Το στοιχείο πρέπει να έχει ένα context. |
| ItemPeroidTypeConflictWithContext | `16` | Το στοιχείο έχει σύγκρουση τύπου περιόδου με το context. |
| ItemNumericNoUnit | `17` | Το στοιχείο είναι αριθμητικό και πρέπει να έχει μονάδα. |
| MonetaryItemNoSingleUnitMeasure | `18` | Το στοιχείο είναι τύπου χρηματικού και πρέπει να έχει ένα μοναδικό μέτρο μονάδας. |
| MonetaryItemNoISO4217 | `19` | Το στοιχείο είναι τύπου χρηματικού και πρέπει να έχει μέτρο μονάδας σε μορφή Iso 4217. |
| ShareItemNoSingleUnitMeasure | `20` | Το στοιχείο είναι τύπου μετοχής και πρέπει να έχει ένα μοναδικό μέτρο μονάδας. |
| ShareItemNoShareUnitMeasure | `21` | Το στοιχείο είναι τύπου μετοχής και πρέπει να έχει μέτρο μονάδας xbrli:shares. |
| NillItemWithPrecisionOrDecimals | `22` | Το στοιχείο είναι nil και δεν πρέπει να έχει ούτε ακρίβεια ούτε δεκαδικά. |
| FractionItemWithPrecisionOrDecimals | `23` | Το στοιχείο είναι τύπου κλάσματος και δεν πρέπει να έχει ούτε ακρίβεια ούτε δεκαδικά. |
| NumericItemWithBothPrecisionAndDecimals | `24` | Το στοιχείο είναι αριθμητικού τύπου και δεν πρέπει να έχει και ακρίβεια και δεκαδικά. |
| NumericItemWithoutPrecisionOrDecimals | `25` | Το στοιχείο είναι αριθμητικού τύπου και πρέπει να έχει είτε ακρίβεια είτε δεκαδικά. |
| NonNumericItemWithPrecisionOrDecimals | `26` | Το στοιχείο δεν είναι αριθμητικού τύπου και δεν πρέπει να έχει ούτε ακρίβεια ούτε δεκαδικά. |
| FootnoteArcFromNotFound | `27` | Το τόξο υποσημείωσης δεν μπορεί να βρεθεί από Loc. |
| FootnoteArcToNotFound | `28` | Το τόξο υποσημείωσης δεν μπορεί να βρεθεί προς υποσημείωση. |
| DefinitionArcFromNotFound | `29` | Το τόξο ορισμού δεν μπορεί να βρεθεί από Loc. |
| DefinitionArcToNotFound | `30` | Το τόξο ορισμού δεν μπορεί να βρεθεί προς Loc. |
| EssenceAliasDefinitionArcDifferentType | `31` | Το τόξο Essence-alias Definition έχει διαφορετικούς τύπους. |
| EssenceAliasDefinitionArcDifferentPeriodType | `32` | Το τόξο Essence-alias Definition έχει διαφορετικούς periodTypes. |
| EssenceAliasDefinitionArcDifferentBalance | `33` | Το τόξο Essence-alias Definition έχει διαφορετικά balances. |
| CalculationArcFromNotFound | `34` | Το τόξο υπολογισμού δεν μπορεί να βρεθεί από Loc. |
| CalculationArcToNotFound | `35` | Το τόξο υπολογισμού δεν μπορεί να βρεθεί προς Loc. |
| CalculationArcZeroWeight | `36` | Το τόξο υπολογισμού έχει μηδενικό βάρος. |
| CalculationArcSummationItemNonNumeric | `37` | Το τόξο υπολογισμού στοιχείου άθροισης έχει μη αριθμητική έννοια. |
| CalculationArcIllegalBalancecWeight | `38` | Το τόξο υπολογισμού στοιχείου άθροισης έχει μη αριθμητική έννοια. |
| LabelArcFromNotFound | `39` | Το τόξο ετικέτας δεν μπορεί να βρεθεί από το Loc. |
| LabelArcToNotFound | `40` | Το τόξο ετικέτας δεν μπορεί να βρεθεί προς το Label. |
| PresentationArcFromNotFound | `41` | Το τόξο παρουσίασης δεν μπορεί να βρεθεί από το Loc. |
| PresentationArcToNotFound | `42` | Το τόξο παρουσίασης δεν μπορεί να βρεθεί προς το Loc. |
| PresentationArcPreferredLabelNotFound | `43` | Το τόξο παρουσίασης δεν μπορεί να βρει το preferredLabel. |
| ReferenceArcFromNotFound | `44` | Το τόξο αναφοράς δεν μπορεί να βρεθεί από το Loc. |
| ReferenceArcToNotFound | `45` | Το τόξο αναφοράς δεν μπορεί να βρεθεί προς το Reference. |
| InlineFactMissContext | `46` | Το ενσωματωμένο γεγονός δεν μπορεί να βρει το πλαίσιο. |
| InlineFactMissUnit | `47` | Το ενσωματωμένο γεγονός δεν μπορεί να βρει τη μονάδα. |
| InlineDuplicatedId | `48` | Το ενσωματωμένο έγγραφο Xbrl έχει διπλότυπο id. |
| InlineRelationshipMissFromRef | `49` | Η ενσωματωμένη σχέση δεν μπορεί να βρεθεί από το ref. |
| InlineRelationshipMissToRef | `50` | Η ενσωματωμένη σχέση δεν μπορεί να βρεθεί προς το ref. |
| InlineRelationshipIllegalFromRef | `51` | Η ενσωματωμένη σχέση έχει μη έγκυρο από ref. |
| InlineRelationshipIllegalToRef | `52` | Η ενσωματωμένη σχέση έχει μη έγκυρο προς ref. |
| InlineContinuationNotMatch | `53` | Η ενσωματωμένη συνέχιση έχει μη έγκυρο προς αντιστοίχιση. |
| InlineFootnoteNotlang | `54` | Η ενσωματωμένη υποσημείωση δεν έχει γλώσσα. |
| InlineFractionIllegalChildElement | `55` | Η ενσωματωμένη κλασματική μονάδα έχει μη έγκυρο στοιχείο παιδί. |
| InlineFractionIllegalAttrbuites | `56` | Η ενσωματωμένη κλασματική μονάδα έχει μη έγκυρα χαρακτηριστικά. |
| InlineFractionIllegalAncestor | `57` | Η ενσωματωμένη κλασματική μονάδα έχει μη έγκυρο πρόγονο. |
| InlineFractionTermNegative | `58` | Η ενσωματωμένη κλασματική μονάδα έχει όρο Negative. |
| InlineHeaderIllegalAncestor | `59` | Η ενσωματωμένη κλασματική μονάδα έχει μη έγκυρη ετικέτα. |
| InlineHeaderDisplayNone | `60` | Ο γονικός div κόμβος της ενσωματωμένης κεφαλίδας δεν έχει στυλ "display:none". |
| InlineHeaderIllegalChildElement | `61` | Η ενσωματωμένη κεφαλίδα έχει περισσότερα από ένα στοιχείο "hidden" ή περισσότερα από ένα στοιχείο "resources". |
| InlineNonFractionIllegalAncestor | `62` | Η ενσωματωμένη μη-κλασματική μονάδα έχει μη έγκυρο πρόγονο. |
| InlineNonFractionIllegalChildElement | `63` | Η ενσωματωμένη μη-κλασματική μονάδα έχει μη έγκυρο στοιχείο παιδί. |
| InlineNonFractionIllegalProperties | `64` | Το Inline nonFraction έχει παράνομες Ιδιότητες. |
| InlineNonFractionTermNegative | `65` | Το Inline nonFraction έχει Όρο Αρνητικό. |
| InlineTupleIllegalChildElement | `66` | Το Inline tuple έχει παράνομο στοιχείο. |
| InlineContinuationNoId | `67` | Το στοιχείο ix:continuation ΠΡΕΠΕΙ να έχει χαρακτηριστικό id.. |
| InlineContinuationIllegalAncestor | `68` | Το στοιχείο ix:continuation ΠΡΕΠΕΙ ΝΑ ΜΗΝ είναι απόγονο ενός στοιχείου ix:hidden. |
| InlineExcludeIllegalAncestor | `69` | Το στοιχείο ix:exclude ΠΡΕΠΕΙ να είναι απόγονο τουλάχιστον ενός στοιχείου ix:continuation, ix:footnote ή ix:nonNumeric. |

### Δείτε επίσης

* namespace [Aspose.Finance.Xbrl.Validator](../../aspose.finance.xbrl.validator)
* assembly [Aspose.Finance](../../)

<!-- ΜΗΝ ΕΠΕΞΕΡΓΑΣΕΤΕ: δημιουργήθηκε από το xmldocmd για το Aspose.Finance.dll -->
