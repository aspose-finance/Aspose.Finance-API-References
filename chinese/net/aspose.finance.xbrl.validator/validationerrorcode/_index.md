---
title: "ValidationErrorCode"
second_title: "Aspose.Finance 适用于 .NET API 参考"
description: "验证错误代码枚举。"
type: docs
weight: 8210
url: /zh/net/aspose.finance.xbrl.validator/validationerrorcode/
---
## ValidationErrorCode enumeration

验证错误代码枚举。

```csharp
public enum ValidationErrorCode
```

### 值

| 名称 | 值 | 描述 |
| --- | --- | --- |
| SchemaRefNoTypeSimple | `0` | SchemaRef 类型必须出现，并且必须具有固定内容 "simple"。 |
| SchemaRefNoHref | `1` | SchemaRef 必须具有 href 属性。 |
| ContextNoId | `2` | Context id 必须包含 id 属性。 |
| ContextNoEntity | `3` | entity 元素是 context 元素的必需内容。 |
| ContextEntityNoIdentifier | `4` | entity 元素必须包含 identifier 元素。 |
| ContextPeriodNoStartTime | `5` | Context peroid 类型为 duration，但没有开始日期。 |
| ContextPeriodNoEndTime | `6` | Context peroid 类型为 duration，但没有结束日期。 |
| ContextPeriodStartAfterEnd | `7` | Context peroid 类型为 duration，但结束日期早于开始日期。 |
| ContextInstantNoTime | `8` | 上下文期间类型为即时，但没有即时日期。 |
| ContextScenarioXbrlNamespace | `9` | 上下文场景不能包含 xbrl 命名空间节点。 |
| ContextScenarioXbrlSubstitutionGroup | `10` | 上下文场景不能拥有在 xbrl 命名空间中定义的元素的替代组中的元素。 |
| ContextScenarioEmpty | `11` | 上下文场景不能为空" |
| ContextSegmentXbrlNamespace | `12` | 上下文段不能包含 xbrl 命名空间节点。 |
| ContextSegmentXbrlSubstitutionGroup | `13` | 上下文段不能拥有在 xbrl 命名空间中定义的元素的替代组中的元素。 |
| ContextSegmentEmpty | `14` | 上下文段不能为空 |
| ItemNoContext | `15` | 项目必须具有上下文。 |
| ItemPeroidTypeConflictWithContext | `16` | 项目的期间类型与上下文冲突。 |
| ItemNumericNoUnit | `17` | 项目是数值型，必须具有单位。 |
| MonetaryItemNoSingleUnitMeasure | `18` | 项目是货币类型，必须只有一个单位度量。 |
| MonetaryItemNoISO4217 | `19` | 项目是货币类型，必须使用 ISO 4217 样式的单位度量。 |
| ShareItemNoSingleUnitMeasure | `20` | 项目是股份类型，必须只有一个单位度量。 |
| ShareItemNoShareUnitMeasure | `21` | 项目是股份类型，必须使用 xbrli:shares 单位度量。 |
| NillItemWithPrecisionOrDecimals | `22` | 项目为 nil，不能具有精度或小数位。 |
| FractionItemWithPrecisionOrDecimals | `23` | 项目是分数类型，不能具有精度或小数位。 |
| NumericItemWithBothPrecisionAndDecimals | `24` | 项目是数值类型，不能同时具有精度和小数位。 |
| NumericItemWithoutPrecisionOrDecimals | `25` | 项目是数值类型，必须具有精度或小数位之一。 |
| NonNumericItemWithPrecisionOrDecimals | `26` | 项目不是数值类型，不能具有精度或小数位。 |
| FootnoteArcFromNotFound | `27` | 脚注弧无法从 Loc 找到。 |
| FootnoteArcToNotFound | `28` | 脚注弧无法找到目标脚注。 |
| DefinitionArcFromNotFound | `29` | 定义弧无法从 Loc 找到。 |
| DefinitionArcToNotFound | `30` | 定义弧无法找到目标 Loc。 |
| EssenceAliasDefinitionArcDifferentType | `31` | Essence-alias 定义弧具有不同的类型。 |
| EssenceAliasDefinitionArcDifferentPeriodType | `32` | Essence-alias 定义弧具有不同的 periodTypes。 |
| EssenceAliasDefinitionArcDifferentBalance | `33` | Essence-alias Definition arc 有不同的平衡。 |
| CalculationArcFromNotFound | `34` | 计算弧无法从 Loc 找到。 |
| CalculationArcToNotFound | `35` | 计算弧无法找到至 Loc。 |
| CalculationArcZeroWeight | `36` | 计算弧的权重为零。 |
| CalculationArcSummationItemNonNumeric | `37` | 求和项计算弧具有非数值概念。 |
| CalculationArcIllegalBalancecWeight | `38` | 求和项计算弧具有非数值概念。 |
| LabelArcFromNotFound | `39` | 标签弧无法从 Loc 找到。 |
| LabelArcToNotFound | `40` | 标签弧无法找到至 Label。 |
| PresentationArcFromNotFound | `41` | 呈现弧无法从 Loc 找到。 |
| PresentationArcToNotFound | `42` | 呈现弧无法找到至 Loc。 |
| PresentationArcPreferredLabelNotFound | `43` | 呈现弧无法找到 preferredLabel。 |
| ReferenceArcFromNotFound | `44` | 引用弧无法从 Loc 找到。 |
| ReferenceArcToNotFound | `45` | 引用弧无法找到至 Reference。 |
| InlineFactMissContext | `46` | 内联事实无法找到上下文。 |
| InlineFactMissUnit | `47` | 内联事实无法找到单位。 |
| InlineDuplicatedId | `48` | 内联 Xbrl 文档具有重复的 id。 |
| InlineRelationshipMissFromRef | `49` | 内联关系无法从 ref 找到。 |
| InlineRelationshipMissToRef | `50` | 内联关系无法找到至 ref。 |
| InlineRelationshipIllegalFromRef | `51` | 内联关系的 from ref 非法。 |
| InlineRelationshipIllegalToRef | `52` | 内联关系的 to ref 非法。 |
| InlineContinuationNotMatch | `53` | 内联 Continuation 的 to match 非法。 |
| InlineFootnoteNotlang | `54` | 内联脚注没有语言。 |
| InlineFractionIllegalChildElement | `55` | 内联分数具有非法的子元素。 |
| InlineFractionIllegalAttrbuites | `56` | 内联分数具有非法属性。 |
| InlineFractionIllegalAncestor | `57` | 内联分数具有非法的祖先。 |
| InlineFractionTermNegative | `58` | 内联分数的 Term 为负。 |
| InlineHeaderIllegalAncestor | `59` | Inline Fraction 包含非法标签。 |
| InlineHeaderDisplayNone | `60` | Inline header 父 div 节点没有 \"display:none\" 样式。 |
| InlineHeaderIllegalChildElement | `61` | Inline header 包含多个 \"hidden\" 元素或多个 \"resources\" 元素。 |
| InlineNonFractionIllegalAncestor | `62` | Inline nonFraction 包含非法的祖先。 |
| InlineNonFractionIllegalChildElement | `63` | Inline nonFraction 包含非法的子元素。 |
| InlineNonFractionIllegalProperties | `64` | Inline nonFraction 包含非法属性。 |
| InlineNonFractionTermNegative | `65` | Inline nonFraction 包含负向术语。 |
| InlineTupleIllegalChildElement | `66` | Inline tuple 包含非法元素。 |
| InlineContinuationNoId | `67` | ix:continuation 元素必须具有 id 属性。 |
| InlineContinuationIllegalAncestor | `68` | ix:continuation 元素不得是 ix:hidden 元素的后代。 |
| InlineExcludeIllegalAncestor | `69` | ix:exclude 元素必须是至少一个 ix:continuation、ix:footnote 或 ix:nonNumeric 元素的后代。 |

### 另请参见

* namespace [Aspose.Finance.Xbrl.Validator](../../aspose.finance.xbrl.validator)
* assembly [Aspose.Finance](../../)

<!-- 请勿编辑：由 xmldocmd 为 Aspose.Finance.dll 生成 -->
