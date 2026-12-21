---
title: "Item"
second_title: "Aspose.Finance for .NET API 참조"
description: "Item은 XBRL item 요소의 대체 그룹에 속하는 요소입니다. 단순 사실의 값을 포함하고 숫자 항목을 올바르게 해석하는 데 필요한 컨텍스트와 단위에 대한 참조를 포함합니다."
type: docs
weight: 7800
url: /ko/net/aspose.finance.xbrl/item/
---
## Item class

Item은 XBRL item 요소의 대체 그룹에 속하는 요소입니다. 이는 단순 Fact의 값을 포함하고 해당 Fact를 올바르게 해석하는 데 필요한 컨텍스트(및 숫자 Item의 경우 단위)에 대한 참조를 포함합니다.

```csharp
public class Item : Fact
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [Item](item)(Concept) | [`Item`](../item) 클래스의 새 인스턴스를 초기화합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [ContextRef](../../aspose.finance.xbrl/item/contextref) { get; set; } | [`Context`](../context)에 대한 참조를 가져오거나 설정합니다. |
| [Decimals](../../aspose.finance.xbrl/item/decimals) { get; set; } | 소수 값을 가져오거나 설정합니다. |
| [Id](../../aspose.finance.xbrl/fact/id) { get; set; } | Fact의 id를 가져오거나 설정합니다. |
| [InfiniteDecimals](../../aspose.finance.xbrl/item/infinitedecimals) { get; set; } | 이 항목에 무한 소수가 있는지 여부를 가져오거나 설정합니다. |
| [InfinitePrecision](../../aspose.finance.xbrl/item/infiniteprecision) { get; set; } | 이 항목에 무한 정밀도가 있는지 여부를 가져오거나 설정합니다. |
| [Name](../../aspose.finance.xbrl/fact/name) { get; set; } | Fact의 정규화된 이름을 가져오거나 설정합니다. |
| [NilSpecified](../../aspose.finance.xbrl/item/nilspecified) { get; set; } | 이 항목이 nil인지 여부를 가져오거나 설정합니다. |
| [Precision](../../aspose.finance.xbrl/item/precision) { get; set; } | 정밀도를 가져오거나 설정합니다. |
| [SchemaConcept](../../aspose.finance.xbrl/item/schemaconcept) { get; } | 개념을 가져옵니다. |
| [UnitRef](../../aspose.finance.xbrl/item/unitref) { get; set; } | [`Unit`](../unit) 에 대한 참조를 가져오거나 설정합니다. |
| [Value](../../aspose.finance.xbrl/item/value) { get; set; } | 값을 가져오거나 설정합니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [IsTextBlock](../../aspose.finance.xbrl/item/istextblock)() | 이 항목이 텍스트 블록인지 확인합니다. |

### 또 보기

* class [Fact](../fact)
* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- 수정 금지: Aspose.Finance.dll용 xmldocmd에 의해 생성됨 -->
