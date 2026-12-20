---
title: "ValidationErrorCode"
second_title: "مرجع API لـ Aspose.Finance لـ .NET"
description: "تعداد رموز أخطاء التحقق."
type: docs
weight: 8210
url: /ar/net/aspose.finance.xbrl.validator/validationerrorcode/
---
## ValidationErrorCode enumeration

تعداد رموز أخطاء التحقق.

```csharp
public enum ValidationErrorCode
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| SchemaRefNoTypeSimple | `0` | يجب أن يحدث نوع SchemaRef ويجب أن يحتوي على المحتوى الثابت "simple". |
| SchemaRefNoHref | `1` | يجب أن يحتوي SchemaRef على سمة href. |
| ContextNoId | `2` | يجب أن يتضمن معرف Context سمة id. |
| ContextNoEntity | `3` | عنصر الكيان هو المحتوى المطلوب لعنصر السياق. |
| ContextEntityNoIdentifier | `4` | يجب أن يحتوي عنصر الكيان على عنصر معرف. |
| ContextPeriodNoStartTime | `5` | نوع Context peroid هو مدة، ولكن لا يوجد تاريخ بدء. |
| ContextPeriodNoEndTime | `6` | نوع Context peroid هو مدة، ولكن لا يوجد تاريخ انتهاء. |
| ContextPeriodStartAfterEnd | `7` | نوع Context peroid هو مدة، ولكن تاريخ الانتهاء قبل تاريخ البدء. |
| ContextInstantNoTime | `8` | نوع فترة السياق هو فوري، ولكن لا يحتوي على تاريخ فوري. |
| ContextScenarioXbrlNamespace | `9` | سيناريو السياق لا يمكن أن يحتوي على عقدة مساحة الاسم xbrl. |
| ContextScenarioXbrlSubstitutionGroup | `10` | سيناريو السياق لا يمكن أن يحتوي على عنصر في مجموعة الاستبدال للعناصر المعرفة في مساحة الاسم xbrl. |
| ContextScenarioEmpty | `11` | سيناريو السياق لا يمكن أن يكون فارغًا\" |
| ContextSegmentXbrlNamespace | `12` | جزء السياق لا يمكن أن يحتوي على عقدة مساحة الاسم xbrl. |
| ContextSegmentXbrlSubstitutionGroup | `13` | جزء السياق لا يمكن أن يحتوي على عنصر في مجموعة الاستبدال للعناصر المعرفة في مساحة الاسم xbrl. |
| ContextSegmentEmpty | `14` | جزء السياق لا يمكن أن يكون فارغًا |
| ItemNoContext | `15` | يجب أن يحتوي العنصر على سياق. |
| ItemPeroidTypeConflictWithContext | `16` | العنصر لديه تعارض في نوع الفترة مع السياق. |
| ItemNumericNoUnit | `17` | العنصر رقمي ويجب أن يحتوي على وحدة. |
| MonetaryItemNoSingleUnitMeasure | `18` | العنصر من النوع النقدي ويجب أن يحتوي على قياس وحدة واحدة. |
| MonetaryItemNoISO4217 | `19` | العنصر من النوع النقدي ويجب أن يحتوي على قياس وحدة بنمط Iso 4217. |
| ShareItemNoSingleUnitMeasure | `20` | العنصر من نوع السهم ويجب أن يحتوي على قياس وحدة واحدة. |
| ShareItemNoShareUnitMeasure | `21` | العنصر من نوع السهم ويجب أن يحتوي على قياس وحدة xbrli:shares. |
| NillItemWithPrecisionOrDecimals | `22` | العنصر nil ولا يجب أن يحتوي على الدقة أو الكسور العشرية. |
| FractionItemWithPrecisionOrDecimals | `23` | العنصر من نوع الكسر ولا يجب أن يحتوي على الدقة أو الكسور العشرية. |
| NumericItemWithBothPrecisionAndDecimals | `24` | العنصر من النوع الرقمي ولا يجب أن يحتوي على كل من الدقة والكسور العشرية. |
| NumericItemWithoutPrecisionOrDecimals | `25` | العنصر من النوع الرقمي ويجب أن يحتوي على إما الدقة أو الكسور العشرية. |
| NonNumericItemWithPrecisionOrDecimals | `26` | العنصر ليس من النوع الرقمي ولا يجب أن يحتوي على الدقة أو الكسور العشرية. |
| FootnoteArcFromNotFound | `27` | قوس الحاشية لا يمكن العثور على المصدر من Loc. |
| FootnoteArcToNotFound | `28` | قوس الحاشية لا يمكن العثور على الهدف إلى الحاشية. |
| DefinitionArcFromNotFound | `29` | قوس التعريف لا يمكن العثور على المصدر من Loc. |
| DefinitionArcToNotFound | `30` | قوس التعريف لا يمكن العثور على الهدف إلى Loc. |
| EssenceAliasDefinitionArcDifferentType | `31` | قوس تعريف Essence-alias يحتوي على أنواع مختلفة. |
| EssenceAliasDefinitionArcDifferentPeriodType | `32` | قوس تعريف Essence-alias يحتوي على أنواع فترات مختلفة. |
| EssenceAliasDefinitionArcDifferentBalance | `33` | قوس تعريف Essence-alias يحتوي على توازنات مختلفة. |
| CalculationArcFromNotFound | `34` | قوس الحساب لا يمكنه العثور على من Loc. |
| CalculationArcToNotFound | `35` | قوس الحساب لا يمكنه العثور على إلى Loc. |
| CalculationArcZeroWeight | `36` | قوس الحساب لديه وزن صفر. |
| CalculationArcSummationItemNonNumeric | `37` | قوس حساب عنصر الجمع يحتوي على مفهوم غير رقمي. |
| CalculationArcIllegalBalancecWeight | `38` | قوس حساب عنصر الجمع يحتوي على مفهوم غير رقمي. |
| LabelArcFromNotFound | `39` | قوس التسمية لا يمكنه العثور على من Loc. |
| LabelArcToNotFound | `40` | قوس التسمية لا يمكنه العثور على إلى Label. |
| PresentationArcFromNotFound | `41` | قوس العرض لا يمكنه العثور على من Loc. |
| PresentationArcToNotFound | `42` | قوس العرض لا يمكنه العثور على إلى Loc. |
| PresentationArcPreferredLabelNotFound | `43` | قوس العرض لا يمكنه العثور على preferredLabel. |
| ReferenceArcFromNotFound | `44` | قوس المرجع لا يمكنه العثور على من Loc. |
| ReferenceArcToNotFound | `45` | قوس المرجع لا يمكنه العثور على إلى Reference. |
| InlineFactMissContext | `46` | الـ Inline Fact لا يمكنه العثور على السياق. |
| InlineFactMissUnit | `47` | الـ Inline Fact لا يمكنه العثور على الوحدة. |
| InlineDuplicatedId | `48` | وثيقة Inline Xbrl تحتوي على معرف مكرر. |
| InlineRelationshipMissFromRef | `49` | العلاقة Inline لا يمكنها العثور على من ref. |
| InlineRelationshipMissToRef | `50` | العلاقة Inline لا يمكنها العثور على إلى ref. |
| InlineRelationshipIllegalFromRef | `51` | العلاقة Inline تحتوي على مرجع من غير قانوني. |
| InlineRelationshipIllegalToRef | `52` | العلاقة Inline تحتوي على مرجع إلى غير قانوني. |
| InlineContinuationNotMatch | `53` | الـ Inline Continuation يحتوي على مطابقة غير قانونية. |
| InlineFootnoteNotlang | `54` | الـ Inline Footnote لا يحتوي على لغة. |
| InlineFractionIllegalChildElement | `55` | الـ Inline Fraction يحتوي على عنصر فرعي غير قانوني. |
| InlineFractionIllegalAttrbuites | `56` | الـ Inline Fraction يحتوي على سمات غير قانونية. |
| InlineFractionIllegalAncestor | `57` | الـ Inline Fraction يحتوي على سلف غير قانوني. |
| InlineFractionTermNegative | `58` | الـ Inline Fraction يحتوي على مصطلح سالب. |
| InlineHeaderIllegalAncestor | `59` | Inline Fraction يحتوي على علامة غير صالحة. |
| InlineHeaderDisplayNone | `60` | العنصر الأب div الخاص بـ Inline header لا يحتوي على نمط \"display:none\". |
| InlineHeaderIllegalChildElement | `61` | Inline header يحتوي على أكثر من عنصر \"hidden\" أو أكثر من عنصر \"resources\". |
| InlineNonFractionIllegalAncestor | `62` | Inline nonFraction يحتوي على سلف غير صالح. |
| InlineNonFractionIllegalChildElement | `63` | Inline nonFraction يحتوي على عنصر طفل غير صالح. |
| InlineNonFractionIllegalProperties | `64` | Inline nonFraction يحتوي على خصائص غير صالحة. |
| InlineNonFractionTermNegative | `65` | Inline nonFraction يحتوي على مصطلح سالب. |
| InlineTupleIllegalChildElement | `66` | Inline tuple يحتوي على عنصر غير صالح. |
| InlineContinuationNoId | `67` | يجب أن يحتوي عنصر ix:continuation على سمة id.. |
| InlineContinuationIllegalAncestor | `68` | يجب ألا يكون عنصر ix:continuation تابعًا لعنصر ix:hidden. |
| InlineExcludeIllegalAncestor | `69` | يجب أن يكون عنصر ix:exclude تابعًا لعنصر واحد على الأقل من ix:continuation أو ix:footnote أو ix:nonNumeric. |

### انظر أيضًا

* namespace [Aspose.Finance.Xbrl.Validator](../../aspose.finance.xbrl.validator)
* assembly [Aspose.Finance](../../)

<!-- لا تقم بالتعديل: تم الإنشاء بواسطة xmldocmd لـ Aspose.Finance.dll -->
