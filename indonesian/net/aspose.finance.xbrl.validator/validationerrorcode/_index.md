---
title: "ValidationErrorCode"
second_title: "Aspose.Finance untuk .NET Referensi API"
description: "Enum kode kesalahan validasi."
type: docs
weight: 8210
url: /id/net/aspose.finance.xbrl.validator/validationerrorcode/
---
## ValidationErrorCode enumeration

Enum kode kesalahan validasi.

```csharp
public enum ValidationErrorCode
```

### Nilai

| Nama | Nilai | Deskripsi |
| --- | --- | --- |
| SchemaRefNoTypeSimple | `0` | Tipe SchemaRef HARUS muncul dan HARUS memiliki konten tetap "simple". |
| SchemaRefNoHref | `1` | SchemaRef HARUS memiliki atribut href. |
| ContextNoId | `2` | id Context HARUS menyertakan atribut id. |
| ContextNoEntity | `3` | Elemen entity adalah konten yang diperlukan dari elemen context. |
| ContextEntityNoIdentifier | `4` | Elemen entity HARUS berisi elemen identifier. |
| ContextPeriodNoStartTime | `5` | Tipe peroid Context adalah durasi, tetapi tidak memiliki tanggal mulai. |
| ContextPeriodNoEndTime | `6` | Tipe peroid Context adalah durasi, tetapi tidak memiliki tanggal akhir. |
| ContextPeriodStartAfterEnd | `7` | Tipe peroid Context adalah durasi, tetapi tanggal akhir berada sebelum tanggal mulai. |
| ContextInstantNoTime | `8` | Tipe peroid Context adalah instant, tetapi tidak memiliki tanggal instant. |
| ContextScenarioXbrlNamespace | `9` | Skenario Context tidak dapat memiliki node namespace xbrl. |
| ContextScenarioXbrlSubstitutionGroup | `10` | Skenario Context tidak dapat memiliki elemen dalam grup substitusi untuk elemen yang didefinisikan dalam namespace xbrl. |
| ContextScenarioEmpty | `11` | Skenario Context tidak dapat kosong" |
| ContextSegmentXbrlNamespace | `12` | Segmen Context tidak dapat memiliki node namespace xbrl. |
| ContextSegmentXbrlSubstitutionGroup | `13` | Segmen konteks tidak dapat memiliki elemen dalam grup substitusi untuk elemen yang didefinisikan dalam namespace xbrl. |
| ContextSegmentEmpty | `14` | Segmen konteks tidak dapat kosong |
| ItemNoContext | `15` | Item harus memiliki konteks. |
| ItemPeroidTypeConflictWithContext | `16` | Item memiliki konflik tipe periode dengan konteks. |
| ItemNumericNoUnit | `17` | Item bersifat numerik dan harus memiliki unit. |
| MonetaryItemNoSingleUnitMeasure | `18` | Item berjenis moneter dan harus memiliki satu ukuran unit. |
| MonetaryItemNoISO4217 | `19` | Item berjenis moneter dan harus memiliki ukuran unit gaya Iso 4217. |
| ShareItemNoSingleUnitMeasure | `20` | Item berjenis saham dan harus memiliki satu ukuran unit. |
| ShareItemNoShareUnitMeasure | `21` | Item berjenis saham dan harus memiliki ukuran unit xbrli:shares. |
| NillItemWithPrecisionOrDecimals | `22` | Item bernilai nil dan tidak boleh memiliki presisi atau desimal. |
| FractionItemWithPrecisionOrDecimals | `23` | Item berjenis pecahan dan tidak boleh memiliki presisi atau desimal. |
| NumericItemWithBothPrecisionAndDecimals | `24` | Item berjenis numerik dan tidak boleh memiliki presisi dan desimal sekaligus. |
| NumericItemWithoutPrecisionOrDecimals | `25` | Item berjenis numerik dan harus memiliki presisi atau desimal. |
| NonNumericItemWithPrecisionOrDecimals | `26` | Item bukan berjenis numerik dan tidak boleh memiliki presisi atau desimal. |
| FootnoteArcFromNotFound | `27` | Arc catatan kaki tidak dapat menemukan dari Loc. |
| FootnoteArcToNotFound | `28` | Arc catatan kaki tidak dapat menemukan ke catatan kaki. |
| DefinitionArcFromNotFound | `29` | Arc definisi tidak dapat menemukan dari Loc. |
| DefinitionArcToNotFound | `30` | Arc definisi tidak dapat menemukan ke Loc. |
| EssenceAliasDefinitionArcDifferentType | `31` | Arc Definisi essence-alias memiliki tipe yang berbeda. |
| EssenceAliasDefinitionArcDifferentPeriodType | `32` | Arc Definisi essence-alias memiliki periodTypes yang berbeda. |
| EssenceAliasDefinitionArcDifferentBalance | `33` | Arc Definisi essence-alias memiliki balances yang berbeda. |
| CalculationArcFromNotFound | `34` | Arc perhitungan tidak dapat menemukan dari Loc. |
| CalculationArcToNotFound | `35` | Arc perhitungan tidak dapat menemukan ke Loc. |
| CalculationArcZeroWeight | `36` | Arc perhitungan memiliki bobot nol. |
| CalculationArcSummationItemNonNumeric | `37` | Arc perhitungan item penjumlahan memiliki konsep non numerik. |
| CalculationArcIllegalBalancecWeight | `38` | Arc perhitungan item penjumlahan memiliki konsep non numerik. |
| LabelArcFromNotFound | `39` | Label arc tidak dapat menemukan dari Loc. |
| LabelArcToNotFound | `40` | Label arc tidak dapat menemukan ke Label. |
| PresentationArcFromNotFound | `41` | Presentation arc tidak dapat menemukan dari Loc. |
| PresentationArcToNotFound | `42` | Presentation arc tidak dapat menemukan ke Loc. |
| PresentationArcPreferredLabelNotFound | `43` | Presentation arc tidak dapat menemukan preferredLabel. |
| ReferenceArcFromNotFound | `44` | Reference arc tidak dapat menemukan dari Loc. |
| ReferenceArcToNotFound | `45` | Reference arc tidak dapat menemukan ke Reference. |
| InlineFactMissContext | `46` | Inline Fact tidak dapat menemukan konteks. |
| InlineFactMissUnit | `47` | Inline Fact tidak dapat menemukan unit. |
| InlineDuplicatedId | `48` | Inline Xbrl document memiliki id yang duplikat. |
| InlineRelationshipMissFromRef | `49` | Inline relationship tidak dapat menemukan dari ref. |
| InlineRelationshipMissToRef | `50` | Inline relationship tidak dapat menemukan ke ref. |
| InlineRelationshipIllegalFromRef | `51` | Inline relationship memiliki ref dari yang ilegal. |
| InlineRelationshipIllegalToRef | `52` | Inline relationship memiliki ref ke yang ilegal. |
| InlineContinuationNotMatch | `53` | Inline Continuation memiliki pencocokan ke yang ilegal. |
| InlineFootnoteNotlang | `54` | Inline Footnote tidak memiliki bahasa. |
| InlineFractionIllegalChildElement | `55` | Inline Fraction memiliki elemen anak yang ilegal. |
| InlineFractionIllegalAttrbuites | `56` | Inline Fraction memiliki atribut yang ilegal. |
| InlineFractionIllegalAncestor | `57` | Inline Fraction memiliki Ancestor yang ilegal. |
| InlineFractionTermNegative | `58` | Inline Fraction memiliki Term Negative. |
| InlineHeaderIllegalAncestor | `59` | Inline Fraction memiliki tag yang ilegal. |
| InlineHeaderDisplayNone | `60` | Node div ayah header inline tidak memiliki gaya "display:none". |
| InlineHeaderIllegalChildElement | `61` | Header inline memiliki lebih dari satu elemen "hidden" atau lebih dari satu elemen "resources". |
| InlineNonFractionIllegalAncestor | `62` | Inline nonFraction memiliki Ancestor yang ilegal. |
| InlineNonFractionIllegalChildElement | `63` | Inline nonFraction memiliki Child Elemnt yang ilegal. |
| InlineNonFractionIllegalProperties | `64` | Inline nonFraction memiliki Properti yang tidak sah. |
| InlineNonFractionTermNegative | `65` | Inline nonFraction memiliki Istilah Negatif. |
| InlineTupleIllegalChildElement | `66` | Inline tuple memiliki elemen yang tidak sah. |
| InlineContinuationNoId | `67` | Elemen ix:continuation MUST memiliki atribut id. |
| InlineContinuationIllegalAncestor | `68` | Elemen ix:continuation MUST NOT menjadi turunan dari elemen ix:hidden. |
| InlineExcludeIllegalAncestor | `69` | Elemen ix:exclude MUST menjadi turunan dari setidaknya satu elemen ix:continuation, ix:footnote, atau ix:nonNumeric. |

### Lihat Juga

* namespace [Aspose.Finance.Xbrl.Validator](../../aspose.finance.xbrl.validator)
* assembly [Aspose.Finance](../../)

<!-- JANGAN EDIT: dihasilkan oleh xmldocmd untuk Aspose.Finance.dll -->
