---
title: "ValidationErrorCode"
second_title: "Aspose.Finance for .NET API 참조"
description: "검증 오류 코드 열거형."
type: docs
weight: 8210
url: /ko/net/aspose.finance.xbrl.validator/validationerrorcode/
---
## ValidationErrorCode enumeration

검증 오류 코드 열거형.

```csharp
public enum ValidationErrorCode
```

### 값

| 이름 | 값 | 설명 |
| --- | --- | --- |
| SchemaRefNoTypeSimple | `0` | SchemaRef 유형은 반드시 발생해야 하며 고정된 내용 "simple"을 가져야 합니다. |
| SchemaRefNoHref | `1` | SchemaRef는 href 속성을 가져야 합니다. |
| ContextNoId | `2` | Context id는 id 속성을 포함해야 합니다. |
| ContextNoEntity | `3` | entity 요소는 context 요소의 필수 내용입니다. |
| ContextEntityNoIdentifier | `4` | entity 요소는 identifier 요소를 포함해야 합니다. |
| ContextPeriodNoStartTime | `5` | Context peroid 유형은 duration이지만 시작 날짜가 없습니다. |
| ContextPeriodNoEndTime | `6` | Context peroid 유형은 duration이지만 종료 날짜가 없습니다. |
| ContextPeriodStartAfterEnd | `7` | Context peroid 유형은 duration이며, 종료 날짜가 시작 날짜보다 앞섭니다. |
| ContextInstantNoTime | `8` | Context peroid 유형은 instant이지만 instant 날짜가 없습니다. |
| ContextScenarioXbrlNamespace | `9` | Context 시나리오에 xbrl 네임스페이스 노드가 있을 수 없습니다. |
| ContextScenarioXbrlSubstitutionGroup | `10` | Context 시나리오에 xbrl 네임스페이스에 정의된 요소들의 대체 그룹에 속하는 요소가 있을 수 없습니다. |
| ContextScenarioEmpty | `11` | Context 시나리오는 비어 있을 수 없습니다" |
| ContextSegmentXbrlNamespace | `12` | Context 세그먼트에 xbrl 네임스페이스 노드가 있을 수 없습니다. |
| ContextSegmentXbrlSubstitutionGroup | `13` | 컨텍스트 세그먼트는 xbrl 네임스페이스에 정의된 요소들의 대체 그룹에 있는 요소를 가질 수 없습니다. |
| ContextSegmentEmpty | `14` | 컨텍스트 세그먼트는 비어 있을 수 없습니다. |
| ItemNoContext | `15` | 항목은 컨텍스트를 가져야 합니다. |
| ItemPeroidTypeConflictWithContext | `16` | 항목이 컨텍스트와 기간 유형 충돌이 있습니다. |
| ItemNumericNoUnit | `17` | 항목은 숫자이며 단위를 가져야 합니다. |
| MonetaryItemNoSingleUnitMeasure | `18` | 항목은 통화 유형이며 단일 단위 측정값을 가져야 합니다. |
| MonetaryItemNoISO4217 | `19` | 항목은 통화 유형이며 Iso 4217 스타일의 단위 측정값을 가져야 합니다. |
| ShareItemNoSingleUnitMeasure | `20` | 항목은 주식 유형이며 단일 단위 측정값을 가져야 합니다. |
| ShareItemNoShareUnitMeasure | `21` | 항목은 주식 유형이며 xbrli:shares 단위 측정값을 가져야 합니다. |
| NillItemWithPrecisionOrDecimals | `22` | 항목이 nil이며 정밀도나 소수점 중 하나도 가져서는 안 됩니다. |
| FractionItemWithPrecisionOrDecimals | `23` | 항목은 분수 유형이며 정밀도나 소수점 중 하나도 가져서는 안 됩니다. |
| NumericItemWithBothPrecisionAndDecimals | `24` | 항목은 숫자 유형이며 정밀도와 소수점을 동시에 가져서는 안 됩니다. |
| NumericItemWithoutPrecisionOrDecimals | `25` | 항목은 숫자 유형이며 정밀도 또는 소수점 중 하나를 가져야 합니다. |
| NonNumericItemWithPrecisionOrDecimals | `26` | 항목은 숫자 유형이 아니며 정밀도나 소수점 중 하나도 가져서는 안 됩니다. |
| FootnoteArcFromNotFound | `27` | 각주 호가 Loc에서 찾을 수 없습니다. |
| FootnoteArcToNotFound | `28` | 각주 호가 각주를 찾을 수 없습니다. |
| DefinitionArcFromNotFound | `29` | 정의 호가 Loc에서 찾을 수 없습니다. |
| DefinitionArcToNotFound | `30` | 정의 호가 Loc를 찾을 수 없습니다. |
| EssenceAliasDefinitionArcDifferentType | `31` | Essence-alias Definition arc가 다른 유형을 가지고 있습니다. |
| EssenceAliasDefinitionArcDifferentPeriodType | `32` | Essence-alias Definition arc가 다른 periodTypes를 가지고 있습니다. |
| EssenceAliasDefinitionArcDifferentBalance | `33` | Essence-alias Definition arc가 다른 balances를 가지고 있습니다. |
| CalculationArcFromNotFound | `34` | 계산 호가 Loc에서 찾을 수 없습니다. |
| CalculationArcToNotFound | `35` | 계산 호가 Loc를 찾을 수 없습니다. |
| CalculationArcZeroWeight | `36` | 계산 호의 가중치가 0입니다. |
| CalculationArcSummationItemNonNumeric | `37` | 합계 항목 계산 호가 비숫자 개념을 가지고 있습니다. |
| CalculationArcIllegalBalancecWeight | `38` | 합계 항목 계산 호가 비숫자 개념을 가지고 있습니다. |
| LabelArcFromNotFound | `39` | Label arc를 Loc에서 찾을 수 없습니다. |
| LabelArcToNotFound | `40` | Label arc를 Label로 찾을 수 없습니다. |
| PresentationArcFromNotFound | `41` | Presentation arc를 Loc에서 찾을 수 없습니다. |
| PresentationArcToNotFound | `42` | Presentation arc를 Loc로 찾을 수 없습니다. |
| PresentationArcPreferredLabelNotFound | `43` | Presentation arc가 preferredLabel를 찾을 수 없습니다. |
| ReferenceArcFromNotFound | `44` | Reference arc를 Loc에서 찾을 수 없습니다. |
| ReferenceArcToNotFound | `45` | Reference arc를 Reference로 찾을 수 없습니다. |
| InlineFactMissContext | `46` | Inline Fact가 컨텍스트를 찾을 수 없습니다. |
| InlineFactMissUnit | `47` | Inline Fact가 단위를 찾을 수 없습니다. |
| InlineDuplicatedId | `48` | Inline Xbrl 문서에 중복된 ID가 있습니다. |
| InlineRelationshipMissFromRef | `49` | Inline relationship를 ref에서 찾을 수 없습니다. |
| InlineRelationshipMissToRef | `50` | Inline relationship를 ref로 찾을 수 없습니다. |
| InlineRelationshipIllegalFromRef | `51` | Inline relationship에 잘못된 from ref가 있습니다. |
| InlineRelationshipIllegalToRef | `52` | Inline relationship에 잘못된 to ref가 있습니다. |
| InlineContinuationNotMatch | `53` | Inline Continuation에 잘못된 to match가 있습니다. |
| InlineFootnoteNotlang | `54` | Inline Footnote에 언어가 없습니다. |
| InlineFractionIllegalChildElement | `55` | Inline Fraction에 잘못된 자식 요소가 있습니다. |
| InlineFractionIllegalAttrbuites | `56` | Inline Fraction에 잘못된 속성이 있습니다. |
| InlineFractionIllegalAncestor | `57` | Inline Fraction에 잘못된 상위 요소가 있습니다. |
| InlineFractionTermNegative | `58` | Inline Fraction에 음수 항이 있습니다. |
| InlineHeaderIllegalAncestor | `59` | Inline Fraction에 잘못된 태그가 있습니다. |
| InlineHeaderDisplayNone | `60` | Inline header의 상위 div 노드에 "display:none" 스타일이 없습니다. |
| InlineHeaderIllegalChildElement | `61` | Inline header에 "hidden" 요소가 두 개 이상 또는 "resources" 요소가 두 개 이상 있습니다. |
| InlineNonFractionIllegalAncestor | `62` | Inline nonFraction에 잘못된 상위 요소가 있습니다. |
| InlineNonFractionIllegalChildElement | `63` | Inline nonFraction에 잘못된 자식 요소가 있습니다. |
| InlineNonFractionIllegalProperties | `64` | Inline nonFraction에 잘못된 속성이 있습니다. |
| InlineNonFractionTermNegative | `65` | Inline nonFraction에 Term Negative가 있습니다. |
| InlineTupleIllegalChildElement | `66` | Inline tuple에 잘못된 요소가 있습니다. |
| InlineContinuationNoId | `67` | ix:continuation 요소는 id 속성을 반드시 가져야 합니다.. |
| InlineContinuationIllegalAncestor | `68` | ix:continuation 요소는 ix:hidden 요소의 하위 요소가 되어서는 안 됩니다. |
| InlineExcludeIllegalAncestor | `69` | ix:exclude 요소는 최소 하나의 ix:continuation, ix:footnote 또는 ix:nonNumeric 요소의 하위 요소여야 합니다. |

### 또 보기

* namespace [Aspose.Finance.Xbrl.Validator](../../aspose.finance.xbrl.validator)
* assembly [Aspose.Finance](../../)

<!-- 수정 금지: Aspose.Finance.dll용 xmldocmd에 의해 생성됨 -->
