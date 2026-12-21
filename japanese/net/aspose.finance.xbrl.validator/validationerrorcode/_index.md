---
title: "ValidationErrorCode"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "検証エラーコード列挙型です。"
type: docs
weight: 8210
url: /ja/net/aspose.finance.xbrl.validator/validationerrorcode/
---
## ValidationErrorCode enumeration

検証エラーコード列挙型です。

```csharp
public enum ValidationErrorCode
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| SchemaRefNoTypeSimple | `0` | SchemaRef タイプは必ず存在し、固定コンテンツ "simple" を持たなければなりません。 |
| SchemaRefNoHref | `1` | SchemaRef は href 属性を持たなければなりません。 |
| ContextNoId | `2` | Context id は id 属性を含めなければなりません。 |
| ContextNoEntity | `3` | entity 要素は context 要素の必須コンテンツです。 |
| ContextEntityNoIdentifier | `4` | entity 要素は identifier 要素を含む必要があります |
| ContextPeriodNoStartTime | `5` | Context peroid タイプは duration ですが、開始日がありません。 |
| ContextPeriodNoEndTime | `6` | Context peroid タイプは duration ですが、終了日がありません。 |
| ContextPeriodStartAfterEnd | `7` | Context peroid タイプは duration ですが、終了日が開始日より前です。 |
| ContextInstantNoTime | `8` | Context peroid タイプは instant ですが、インスタント日付がありません。 |
| ContextScenarioXbrlNamespace | `9` | Context scenario は xbrl 名前空間ノードを持つことはできません。 |
| ContextScenarioXbrlSubstitutionGroup | `10` | Context scenario は xbrl 名前空間で定義された要素の置換グループに属する要素を持つことはできません。 |
| ContextScenarioEmpty | `11` | Context scenario は空にできません" |
| ContextSegmentXbrlNamespace | `12` | Context segment は xbrl 名前空間ノードを持つことはできません。 |
| ContextSegmentXbrlSubstitutionGroup | `13` | コンテキスト セグメントは、xbrl 名前空間で定義された要素の置換グループに属する要素を持つことはできません。 |
| ContextSegmentEmpty | `14` | コンテキスト セグメントは空にできません。 |
| ItemNoContext | `15` | 項目にはコンテキストが必要です。 |
| ItemPeroidTypeConflictWithContext | `16` | 項目の期間タイプがコンテキストと矛盾しています。 |
| ItemNumericNoUnit | `17` | 項目は数値であり、単位が必要です。 |
| MonetaryItemNoSingleUnitMeasure | `18` | 項目は通貨タイプで、単一の単位測定が必要です。 |
| MonetaryItemNoISO4217 | `19` | 項目は通貨タイプで、ISO 4217 形式の単位測定が必要です。 |
| ShareItemNoSingleUnitMeasure | `20` | 項目は株式タイプで、単一の単位測定が必要です。 |
| ShareItemNoShareUnitMeasure | `21` | 項目は株式タイプで、xbrli:shares の単位測定が必要です。 |
| NillItemWithPrecisionOrDecimals | `22` | 項目は nil であり、precision または decimals のいずれも持つことはできません。 |
| FractionItemWithPrecisionOrDecimals | `23` | 項目は分数タイプで、precision または decimals のいずれも持つことはできません。 |
| NumericItemWithBothPrecisionAndDecimals | `24` | 項目は数値タイプで、precision と decimals の両方を持つことはできません。 |
| NumericItemWithoutPrecisionOrDecimals | `25` | 項目は数値タイプで、precision または decimals のいずれかが必要です。 |
| NonNumericItemWithPrecisionOrDecimals | `26` | 項目は数値タイプではなく、precision または decimals のいずれも持つことはできません。 |
| FootnoteArcFromNotFound | `27` | 脚注アークが Loc から見つかりません。 |
| FootnoteArcToNotFound | `28` | 脚注アークが対象の脚注を見つけられません。 |
| DefinitionArcFromNotFound | `29` | 定義アークが Loc から見つかりません。 |
| DefinitionArcToNotFound | `30` | 定義アークが対象の Loc を見つけられません。 |
| EssenceAliasDefinitionArcDifferentType | `31` | Essence-alias 定義アークのタイプが異なります。 |
| EssenceAliasDefinitionArcDifferentPeriodType | `32` | Essence-alias 定義アークの periodTypes が異なります。 |
| EssenceAliasDefinitionArcDifferentBalance | `33` | Essence-alias 定義アークのバランスが異なります。 |
| CalculationArcFromNotFound | `34` | 計算アークが Locから見つかりません。 |
| CalculationArcToNotFound | `35` | 計算アークが対象の Loc を見つけられません。 |
| CalculationArcZeroWeight | `36` | 計算アークの重みがゼロです。 |
| CalculationArcSummationItemNonNumeric | `37` | 集計項目の計算アークに数値でない概念があります。 |
| CalculationArcIllegalBalancecWeight | `38` | 集計項目の計算アークに数値でない概念があります。 |
| LabelArcFromNotFound | `39` | Label arc が Loc から見つかりません。 |
| LabelArcToNotFound | `40` | Label arc が Label に見つかりません。 |
| PresentationArcFromNotFound | `41` | Presentation arc が Loc から見つかりません。 |
| PresentationArcToNotFound | `42` | Presentation arc が Loc に見つかりません。 |
| PresentationArcPreferredLabelNotFound | `43` | Presentation arc が preferredLabel を見つけられません。 |
| ReferenceArcFromNotFound | `44` | Reference arc が Loc から見つかりません。 |
| ReferenceArcToNotFound | `45` | Reference arc が Reference に見つかりません。 |
| InlineFactMissContext | `46` | Inline Fact がコンテキストを見つけられません。 |
| InlineFactMissUnit | `47` | Inline Fact がユニットを見つけられません。 |
| InlineDuplicatedId | `48` | Inline Xbrl ドキュメントに重複した ID が存在します。 |
| InlineRelationshipMissFromRef | `49` | Inline relationship が ref から見つかりません。 |
| InlineRelationshipMissToRef | `50` | Inline relationship が ref に見つかりません。 |
| InlineRelationshipIllegalFromRef | `51` | Inline relationship に不正な from ref が含まれています。 |
| InlineRelationshipIllegalToRef | `52` | Inline relationship に不正な to ref が含まれています。 |
| InlineContinuationNotMatch | `53` | Inline Continuation に不正な to match が含まれています。 |
| InlineFootnoteNotlang | `54` | Inline Footnote に lang がありません。 |
| InlineFractionIllegalChildElement | `55` | Inline Fraction に不正な子要素があります。 |
| InlineFractionIllegalAttrbuites | `56` | Inline Fraction に不正な属性があります。 |
| InlineFractionIllegalAncestor | `57` | Inline Fraction に不正な Ancestor が含まれています。 |
| InlineFractionTermNegative | `58` | Inline Fraction に Term Negative が含まれています。 |
| InlineHeaderIllegalAncestor | `59` | Inline Fraction に不正なタグがあります。 |
| InlineHeaderDisplayNone | `60` | Inline header の親 div ノードに "display:none" スタイルが設定されていません。 |
| InlineHeaderIllegalChildElement | `61` | Inline header に "hidden" 要素が複数あるか、"resources" 要素が複数あります。 |
| InlineNonFractionIllegalAncestor | `62` | Inline nonFraction に不正な Ancestor が含まれています。 |
| InlineNonFractionIllegalChildElement | `63` | Inline nonFraction に不正な子要素があります。 |
| InlineNonFractionIllegalProperties | `64` | Inline nonFraction には不正なプロパティがあります。 |
| InlineNonFractionTermNegative | `65` | Inline nonFraction には負の項があります。 |
| InlineTupleIllegalChildElement | `66` | Inline tuple には不正な要素があります。 |
| InlineContinuationNoId | `67` | ix:continuation 要素は id 属性を持つ必要があります。 |
| InlineContinuationIllegalAncestor | `68` | ix:continuation 要素は ix:hidden 要素の子孫であってはなりません。 |
| InlineExcludeIllegalAncestor | `69` | ix:exclude 要素は少なくとも一つの ix:continuation、ix:footnote、または ix:nonNumeric 要素の子孫である必要があります。 |

### 参照

* namespace [Aspose.Finance.Xbrl.Validator](../../aspose.finance.xbrl.validator)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
