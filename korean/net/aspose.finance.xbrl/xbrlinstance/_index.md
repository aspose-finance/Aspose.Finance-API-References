---
title: "XbrlInstance"
second_title: "Aspose.Finance for .NET API 참조"
description: "XBRL 인스턴스는 루트 요소에 xbrl 태그를 가진 XML 조각입니다. XBRL 인스턴스는 비즈니스 보고서 사실들을 포함하며, 각 사실은 지원하는 DTS에 정의된 Concept./concept에 해당합니다. XBRL 인스턴스는 또한 사실을 해석하는 데 필요한 추가 정보를 제공하는 컨텍스트와 단위도 포함합니다."
type: docs
weight: 8250
url: /ko/net/aspose.finance.xbrl/xbrlinstance/
---
## XbrlInstance class

XBRL 인스턴스는 루트 요소에 xbrl 태그를 가진 XML 조각입니다. XBRL 인스턴스는 비즈니스 보고서 사실들을 포함하며, 각 사실은 지원하는 DTS에 정의된 [`Concept`](../concept)와 연결됩니다. XBRL 인스턴스는 또한 사실을 해석하는 데 필요한 추가 정보를 제공하는 컨텍스트와 단위도 포함합니다.

```csharp
public class XbrlInstance
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl/xbrlinstance/arcrolereferences) { get; set; } | XBRL 인스턴스에서 [`ArcroleReference`](../arcrolereference) 객체 컬렉션을 가져오거나 설정합니다. |
| [Contexts](../../aspose.finance.xbrl/xbrlinstance/contexts) { get; set; } | XBRL 인스턴스에서 [`Context`](../context) 객체 컬렉션을 가져오거나 설정합니다. |
| [Facts](../../aspose.finance.xbrl/xbrlinstance/facts) { get; } | XBRL 인스턴스에서 [`Fact`](../fact) 객체 컬렉션을 가져옵니다. |
| [FootnoteLinks](../../aspose.finance.xbrl/xbrlinstance/footnotelinks) { get; set; } | XBRL 인스턴스에서 [`FootnoteLink`](../footnotelink) 객체 컬렉션을 가져오거나 설정합니다. |
| [Items](../../aspose.finance.xbrl/xbrlinstance/items) { get; } | XBRL 인스턴스에서 [`Item`](../item) 객체 컬렉션을 가져옵니다. |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/xbrlinstance/linkbaserefcollection) { get; } | `[`XbrlInstance`](../xbrlinstance)`에서 [`LinkbaseRefCollection`](./linkbaserefcollection)을 가져옵니다. |
| [RoleReferences](../../aspose.finance.xbrl/xbrlinstance/rolereferences) { get; set; } | XBRL 인스턴스에서 [`RoleReference`](../rolereference) 객체 컬렉션을 가져오거나 설정합니다. |
| [SchemaLocation](../../aspose.finance.xbrl/xbrlinstance/schemalocation) { get; set; } | 스키마 위치를 가져오거나 설정합니다. |
| [SchemaRefs](../../aspose.finance.xbrl/xbrlinstance/schemarefs) { get; } | SchemaRef 컬렉션을 가져옵니다. |
| [Units](../../aspose.finance.xbrl/xbrlinstance/units) { get; set; } | XBRL 인스턴스에서 [`Unit`](../unit) 객체 컬렉션을 가져오거나 설정합니다. |
| [ValidationErrors](../../aspose.finance.xbrl/xbrlinstance/validationerrors) { get; } | 검증 오류 컬렉션을 가져옵니다. |
| [XbrlDocument](../../aspose.finance.xbrl/xbrlinstance/xbrldocument) { get; } | 이 인스턴스를 포함하는 [`XbrlDocument`](./xbrldocument)를 가져옵니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [CreateElement](../../aspose.finance.xbrl/xbrlinstance/createelement)(string, string, string) | 새 요소를 생성합니다. |
| [GetAllLinkbaseRefCollections](../../aspose.finance.xbrl/xbrlinstance/getalllinkbaserefcollections)() | XBRL 인스턴스와 스키마 참조에서 모든 linkbase 참조 컬렉션을 가져옵니다. |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getarcroletypebyuri)(string) | 지정된 URI를 가진 ArcroleType을 가져옵니다. |
| [GetConceptById](../../aspose.finance.xbrl/xbrlinstance/getconceptbyid)(string) | 지정된 ID를 가진 개념을 가져옵니다. |
| [GetConceptByLoc](../../aspose.finance.xbrl/xbrlinstance/getconceptbyloc)(Loc) | 로케이터를 통해 개념을 가져옵니다. |
| [GetConceptByName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyname)(string) | 지정된 이름을 가진 개념을 가져옵니다. |
| [GetConceptByUriAndName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyuriandname)(string, string) | 지정된 URI와 이름을 가진 개념을 가져옵니다. |
| [GetContextById](../../aspose.finance.xbrl/xbrlinstance/getcontextbyid)(string) | 지정된 ID를 가진 컨텍스트를 가져옵니다. |
| [GetPresentationLinks](../../aspose.finance.xbrl/xbrlinstance/getpresentationlinks)(string, string) | XBRL 인스턴스의 프레젠테이션 링크를 가져옵니다. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getroletypebyuri)(string) | 지정된 URI를 가진 RoleType을 가져옵니다. |
| [GetUnitById](../../aspose.finance.xbrl/xbrlinstance/getunitbyid)(string) | 지정된 ID를 가진 단위를 가져옵니다. |
| [IsValid](../../aspose.finance.xbrl/xbrlinstance/isvalid)() | 이 XBRL 인스턴스가 유효한지 확인합니다. |
| [Validate](../../aspose.finance.xbrl/xbrlinstance/validate)() | 이 XBRL 인스턴스를 검증합니다. |

### 또 보기

* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- 수정 금지: Aspose.Finance.dll용 xmldocmd에 의해 생성됨 -->
