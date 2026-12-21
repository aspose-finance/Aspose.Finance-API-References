---
title: "ValidationErrorCode"
second_title: "Aspose.Finance .NET için API Referansı"
description: "Doğrulama hata kodu enum."
type: docs
weight: 8210
url: /tr/net/aspose.finance.xbrl.validator/validationerrorcode/
---
## ValidationErrorCode enumeration

Doğrulama hata kodu enum.

```csharp
public enum ValidationErrorCode
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| SchemaRefNoTypeSimple | `0` | SchemaRef türü OLMALI ve sabit "simple" içeriğine sahip OLMALIDIR. |
| SchemaRefNoHref | `1` | SchemaRef bir href özniteliğine sahip OLMALIDIR. |
| ContextNoId | `2` | Context id, id özniteliğini içermelidir. |
| ContextNoEntity | `3` | Entity öğesi, context öğesinin gerekli içeriğidir. |
| ContextEntityNoIdentifier | `4` | Entity öğesi bir identifier öğesi içermelidir. |
| ContextPeriodNoStartTime | `5` | Context peroid türü süredir, ancak başlangıç tarihi yok. |
| ContextPeriodNoEndTime | `6` | Context peroid türü süredir, ancak bitiş tarihi yok. |
| ContextPeriodStartAfterEnd | `7` | Context peroid türü süredir, ancak bitiş tarihi başlangıç tarihinden önce. |
| ContextInstantNoTime | `8` | Context peroid türü anlık, ancak anlık tarih yok. |
| ContextScenarioXbrlNamespace | `9` | Context senaryosu xbrl ad alanı düğümüne sahip olamaz. |
| ContextScenarioXbrlSubstitutionGroup | `10` | Context senaryosu, xbrl ad alanında tanımlı öğeler için ikame grubundaki bir öğeye sahip olamaz. |
| ContextScenarioEmpty | `11` | Context senaryosu boş olamaz" |
| ContextSegmentXbrlNamespace | `12` | Context segmenti xbrl ad alanı düğümüne sahip olamaz. |
| ContextSegmentXbrlSubstitutionGroup | `13` | Bağlam segmenti, xbrl ad alanında tanımlı öğeler için ikame grubundaki öğeyi içeremez. |
| ContextSegmentEmpty | `14` | Bağlam segmenti boş olamaz. |
| ItemNoContext | `15` | Öğenin bir bağlamı olmalıdır. |
| ItemPeroidTypeConflictWithContext | `16` | Öğenin dönem türü bağlamla çelişiyor. |
| ItemNumericNoUnit | `17` | Öğe sayısaldır ve bir birime sahip olmalıdır. |
| MonetaryItemNoSingleUnitMeasure | `18` | Öğe para birimi tipindedir ve tek bir birim ölçüsü olmalıdır. |
| MonetaryItemNoISO4217 | `19` | Öğe para birimi tipindedir ve Iso 4217 stilinde bir birim ölçüsü olmalıdır. |
| ShareItemNoSingleUnitMeasure | `20` | Öğe hisse tipindedir ve tek bir birim ölçüsü olmalıdır. |
| ShareItemNoShareUnitMeasure | `21` | Öğe hisse tipindedir ve xbrli:shares birim ölçüsü olmalıdır. |
| NillItemWithPrecisionOrDecimals | `22` | Öğe boş (nil)dir ve hassasiyet ya da ondalık içermemelidir. |
| FractionItemWithPrecisionOrDecimals | `23` | Öğe kesir tipindedir ve hassasiyet ya da ondalık içermemelidir. |
| NumericItemWithBothPrecisionAndDecimals | `24` | Öğe sayısal tiptedir ve hem hassasiyet hem de ondalık içermemelidir. |
| NumericItemWithoutPrecisionOrDecimals | `25` | Öğe sayısal tiptedir ve ya hassasiyet ya da ondalık içermelidir. |
| NonNumericItemWithPrecisionOrDecimals | `26` | Öğe sayısal tipte değildir ve hassasiyet ya da ondalık içermemelidir. |
| FootnoteArcFromNotFound | `27` | Dipnot yayını Loc'tan bulunamıyor. |
| FootnoteArcToNotFound | `28` | Dipnot yayını dipnota bulunamıyor. |
| DefinitionArcFromNotFound | `29` | Tanım yayını Loc'tan bulunamıyor. |
| DefinitionArcToNotFound | `30` | Tanım yayını Loc'a bulunamıyor. |
| EssenceAliasDefinitionArcDifferentType | `31` | Essence-alias Tanım yayını farklı türlere sahiptir. |
| EssenceAliasDefinitionArcDifferentPeriodType | `32` | Essence-alias Tanım yayını farklı periodTypes değerlerine sahiptir. |
| EssenceAliasDefinitionArcDifferentBalance | `33` | Essence-alias Tanım yayını farklı bakiyelere sahiptir. |
| CalculationArcFromNotFound | `34` | Hesaplama yayını Loc'tan bulunamıyor. |
| CalculationArcToNotFound | `35` | Hesaplama yayını Loc'a bulunamıyor. |
| CalculationArcZeroWeight | `36` | Hesaplama yayınının ağırlığı sıfırdır. |
| CalculationArcSummationItemNonNumeric | `37` | Toplama öğesi hesaplama yayını sayısal olmayan bir kavrama sahiptir. |
| CalculationArcIllegalBalancecWeight | `38` | Toplama öğesi hesaplama yayını sayısal olmayan bir kavrama sahiptir. |
| LabelArcFromNotFound | `39` | Label arc, Loc. kaynağından bulunamıyor. |
| LabelArcToNotFound | `40` | Label arc, Label'a bulunamıyor. |
| PresentationArcFromNotFound | `41` | Presentation arc, Loc. kaynağından bulunamıyor. |
| PresentationArcToNotFound | `42` | Presentation arc, Loc. hedefine bulunamıyor. |
| PresentationArcPreferredLabelNotFound | `43` | Presentation arc, preferredLabel'ı bulamıyor. |
| ReferenceArcFromNotFound | `44` | Reference arc, Loc. kaynağından bulunamıyor. |
| ReferenceArcToNotFound | `45` | Reference arc, Reference hedefinden bulunamıyor. |
| InlineFactMissContext | `46` | Inline Fact, bağlamı bulamıyor. |
| InlineFactMissUnit | `47` | Inline Fact, birimi bulamıyor. |
| InlineDuplicatedId | `48` | Inline Xbrl belgesinde yinelenen id var. |
| InlineRelationshipMissFromRef | `49` | Inline ilişki, ref kaynağından bulunamıyor. |
| InlineRelationshipMissToRef | `50` | Inline ilişki, ref hedefine bulunamıyor. |
| InlineRelationshipIllegalFromRef | `51` | Inline ilişki, geçersiz from ref içeriyor. |
| InlineRelationshipIllegalToRef | `52` | Inline ilişki, geçersiz to ref içeriyor. |
| InlineContinuationNotMatch | `53` | Inline Continuation, geçersiz to match içeriyor. |
| InlineFootnoteNotlang | `54` | Inline Footnote, lang yok. |
| InlineFractionIllegalChildElement | `55` | Inline Fraction, geçersiz childelement içeriyor. |
| InlineFractionIllegalAttrbuites | `56` | Inline Fraction, geçersiz attrbuites içeriyor. |
| InlineFractionIllegalAncestor | `57` | Inline Fraction, geçersiz Ancestor içeriyor. |
| InlineFractionTermNegative | `58` | Inline Fraction, Term Negative içeriyor. |
| InlineHeaderIllegalAncestor | `59` | Inline Fraction, geçersiz tag içeriyor. |
| InlineHeaderDisplayNone | `60` | Inline header baba div düğümünde "display:none" stili yok. |
| InlineHeaderIllegalChildElement | `61` | Inline header, birden fazla "hidden" öğesi veya birden fazla "resources" öğesi içeriyor. |
| InlineNonFractionIllegalAncestor | `62` | Inline nonFraction, geçersiz Ancestor içeriyor. |
| InlineNonFractionIllegalChildElement | `63` | Inline nonFraction, geçersiz Child Elemnt içeriyor. |
| InlineNonFractionIllegalProperties | `64` | Inline nonFraction geçersiz Özelliklere sahiptir. |
| InlineNonFractionTermNegative | `65` | Inline nonFraction negatif Terim içerir. |
| InlineTupleIllegalChildElement | `66` | Inline tuple geçersiz öğeye sahiptir. |
| InlineContinuationNoId | `67` | ix:continuation öğesi bir id özniteliğine sahip MUST olmalıdır.. |
| InlineContinuationIllegalAncestor | `68` | ix:continuation öğesi MUST NOT bir ix:hidden öğesinin alt öğesi olmamalıdır. |
| InlineExcludeIllegalAncestor | `69` | ix:exclude öğesi MUST en az bir ix:continuation, ix:footnote veya ix:nonNumeric öğesinin alt öğesi olmalıdır. |

### Ayrıca Bakınız

* namespace [Aspose.Finance.Xbrl.Validator](../../aspose.finance.xbrl.validator)
* assembly [Aspose.Finance](../../)

<!-- DÜZENLEMEYİN: xmldocmd tarafından oluşturuldu Aspose.Finance.dll için -->
