---
title: "Aspose.Finance.Xbrl"
second_title: "Aspose.Finance for .NET API 참조"
description: 
type: docs
weight: 210
url: /ko/net/aspose.finance.xbrl/
---


## 클래스

| 클래스 | 설명 |
| --- | --- |
| [Arc](./arc) | Arc 유형을 가진 Xlink의 기본 추상 클래스입니다. |
| [ArcroleReference](./arcrolereference) | 이 클래스는 Linkbase 또는 XBRL 인스턴스에서 사용되는 사용자 정의 arcrole 값을 해결하는 데 사용됩니다. |
| [ArcroleType](./arcroletype) | 이 클래스는 사용자 정의 arc 역할 유형을 정의하는 데 사용됩니다. |
| [CalculationArc](./calculationarc) | 이 클래스는 Arc 유형을 가진 [`Xlink`](../aspose.finance.xbrl/xlink)이며, 계산 목적을 위해 개념들이 서로 어떻게 연관되는지를 정의합니다. |
| [CalculationLink](./calculationlink) | 이 클래스는 분류 체계에서 개념들 간의 계산 관계를 설명합니다. |
| [CalculationLinkbaseRef](./calculationlinkbaseref) | 이 클래스는 링크베이스 참조를 계산하는 데 사용됩니다. |
| [Concept](./concept) | 개념은 두 가지 동등한 방식으로 정의됩니다. 구문적 관점에서 개념은 XML 스키마 요소 정의이며, 해당 요소가 아이템 요소 대체 그룹 또는 튜플 요소 대체 그룹에 속하도록 정의합니다. 의미론적 수준에서 개념은 비즈니스 활동의 활동이나 성격에 대해 보고될 수 있는 사실의 종류에 대한 정의입니다. |
| [Context](./context) | 이 클래스는 항목 값들을 이해하기 위한 적절한 컨텍스트를 제공하는 엔터티, 기간 및 시나리오를 포함합니다. |
| [ContextEntity](./contextentity) | `[`Context`](../aspose.finance.xbrl/context)`의 엔터티입니다. |
| [ContextPeriod](./contextperiod) | `[`Context`](../aspose.finance.xbrl/context)`의 기간입니다. |
| [ContextSenario](./contextsenario) | `[`Context`](../aspose.finance.xbrl/context)`의 시나리오입니다. |
| [DefinitionArc](./definitionarc) | 이 클래스는 Arc 유형을 가진 [`Xlink`](../aspose.finance.xbrl/xlink)이며, 개념들 간의 다양한 유형의 관계를 정의합니다. |
| [DefinitionLink](./definitionlink) | 이 클래스는 분류 체계의 개념들 사이에 다양한 잡다한 관계를 포함하도록 설계되었습니다. |
| [DefinitionLinkbaseRef](./definitionlinkbaseref) | 이 클래스는 정의 링크베이스 참조에 사용됩니다. |
| [DimensionMember](./dimensionmember) | 이 클래스는 차원 멤버를 나타냅니다. 이는 https://www.xbrl.org/specification/dimensions/rec-2012-01-25/dimensions-rec-2006-09-18+corrected-errata-2012-01-25-clean.html에 정의되어 있습니다. |
| [Fact](./fact) | Fact는 단순할 수 있으며, 이 경우 값은 단순 콘텐츠로 표현되어야 하고, Fact는 복합적일 수도 있으며, 이 경우 값은 다른 단순 및/또는 복합 Fact로 구성됩니다. 단순 Fact는 [`Item`](../aspose.finance.xbrl/item)으로 표현됩니다. 복합 Fact는 [`Tuple`](../aspose.finance.xbrl/tuple)tuple으로 표현됩니다. |
| [Footnote](./footnote) | 이 클래스는 리소스 유형을 가진 [`Xlink`](../aspose.finance.xbrl/xlink)이며, 이는 [`FootnoteLink`](../aspose.finance.xbrl/footnotelink)에서 허용되는 유일한 리소스입니다. |
| [FootnoteArc](./footnotearc) | 이 클래스는 아크 유형을 가진 [`Xlink`](../aspose.finance.xbrl/xlink)이며, FootnoteLink에 포함됩니다. |
| [FootnoteLink](./footnotelink) | 이 클래스는 XBRL 인스턴스 내 Fact들 간의 비정형 관계를 설명하는 Locator, 리소스 및 아크를 포함합니다. |
| [IOConfig](./ioconfig) |  |
| [Item](./item) | Item은 XBRL item 요소의 대체 그룹에 속하는 요소입니다. 이는 단순 Fact의 값을 포함하고 해당 Fact를 올바르게 해석하는 데 필요한 컨텍스트(및 숫자 Item의 경우 단위)에 대한 참조를 포함합니다. |
| [Label](./label) | 이 클래스는 리소스 유형을 가진 [`Xlink`](../aspose.finance.xbrl/xlink)입니다. 각 분류 체계가 비즈니스 보고 개념 집합을 나타내는 단일 요소 집합을 정의하지만, 해당 개념에 대한 인간이 읽을 수 있는 XBRL 문서(레이블(각 개념의 인간이 읽을 수 있는 이름으로 사용되는 문자열) 및 기타 설명 문서 포함)는 레이블 Linkbase의 리소스 요소에 포함됩니다. |
| [LabelArc](./labelarc) | 이 클래스는 아크 유형을 가진 [`Xlink`](../aspose.finance.xbrl/xlink)이며, 개념을 [`Label`](../aspose.finance.xbrl/label) 리소스와 연결합니다. |
| [LabelLink](./labellink) | 이 클래스는 개념과 해당 개념에 대한 텍스트 문서 및 레이블 간의 관계를 포함하도록 설계되었습니다. |
| [LabelLinkbaseRef](./labellinkbaseref) | 이 클래스는 레이블 링크베이스 참조에 사용됩니다. |
| [LinkbaseRef](./linkbaseref) | 이 클래스는 링크베이스 참조에 사용됩니다. |
| [LinkbaseRefCollection](./linkbaserefcollection) | 스키마 링크베이스 참조의 컬렉션입니다. |
| [LoadOptions](./loadoptions) | 다양한 유형에 대한 파일 로드 옵션을 구성하기 위한 기본 클래스 |
| [Loc](./loc) | 이 클래스는 Locator 유형을 가진 [`Xlink`](../aspose.finance.xbrl/xlink)입니다. |
| [LocalCacheService](./localcacheservice) | 이 클래스는 스키마 및 링크베이스 외부 파일을 위한 로컬 캐시 서비스입니다. |
| [Locator](./locator) | Locator 유형을 가진 Xlink의 기본 추상 클래스입니다. |
| [PresentationArc](./presentationarc) | 이 클래스는 아크 유형을 가진 [`Xlink`](../aspose.finance.xbrl/xlink)이며, 프레젠테이션을 위해 개념들이 서로 어떻게 연결되는지를 정의합니다. |
| [PresentationLink](./presentationlink) | 이 클래스는 분류 체계의 개념들 간의 프레젠테이션 관계를 설명하도록 설계되었습니다. |
| [PresentationLinkbaseRef](./presentationlinkbaseref) | 이 클래스는 프레젠테이션 링크베이스 참조에 사용됩니다. |
| [QualifiedName](./qualifiedname) | XML 스키마 유형 "QName"은 http://www.w3.org/2001/XMLSchema 네임스페이스에 정의되어 있습니다. |
| [Reference](./reference) | 이 클래스는 리소스 유형을 가진 [`Xlink`](../aspose.finance.xbrl/xlink)이며, XBRL 분류 체계가 게시된 비즈니스, 재무 및 회계 문헌의 권위 있는 진술에 개념 정의를 기반하도록 합니다. |
| [ReferenceArc](./referencearc) | 이 클래스는 아크 유형을 가진 [`Xlink`](../aspose.finance.xbrl/xlink)이며, 개념을 참조 리소스와 연결합니다. |
| [ReferenceLink](./referencelink) | 이 클래스는 개념과 해당 개념에 의미를 부여하는 게시된 비즈니스, 재무 및 회계 문헌의 권위 있는 진술에 대한 참조 간의 관계를 포함하도록 설계되었습니다. |
| [ReferenceLinkbaseRef](./referencelinkbaseref) | 이 클래스는 참조 링크베이스 참조에 사용됩니다. |
| [ReferencePart](./referencepart) | [`Reference`](../aspose.finance.xbrl/reference)의 하위 멤버입니다. |
| [Resource](./resource) | Resource 유형을 가진 Xlink의 기본 추상 클래스입니다. |
| [RoleReference](./rolereference) | 이 클래스는 XBRL 인스턴스에서 각주 링크에 사용된 사용자 정의 역할 속성 값 정의를 참조하기 위해 사용됩니다. |
| [RoleType](./roletype) | 이 클래스는 사용자 정의 역할 유형을 정의하는 데 사용됩니다. |
| [SaveOptions](./saveoptions) | 저장 옵션을 나타냅니다. |
| [SchemaRef](./schemaref) | 이 클래스는 XBRL 인스턴스를 지원하는 DTS의 일부가 되는 분류 체계 스키마에 대한 참조입니다. |
| [SchemaRefCollection](./schemarefcollection) | 스키마 참조의 컬렉션입니다. |
| [SecHtmlReportSaveOption](./sechtmlreportsaveoption) | SEC HTML 보고서를 저장하기 위한 옵션을 나타냅니다. |
| [SimpleLink](./simplelink) | 단순 유형 Xlink입니다. |
| [Tuple](./tuple) | 튜플은 XBRL 튜플 요소의 치환 그룹에 속하는 요소입니다. 튜플은 복합 사실의 구성 요소들을 결합하는 데 사용됩니다. 이러한 구성 요소들은 자체가 사실이지만 서로의 관점에서 해석되어야 합니다. 예를 들어, 회사 이사의 이름, 나이 및 보상이 올바르게 이해되기 위해서는 함께 그룹화되어야 합니다. |
| [Unit](./unit) | 이 클래스는 숫자 항목이 측정된 단위를 지정하는 데 사용됩니다. |
| [XbrlDocument](./xbrldocument) | 하나 이상의 XBRL 인스턴스를 포함하는 XBRL 문서입니다. |
| [XbrlException](./xbrlexception) | Aspose.Finance.Xbrl 지정 오류가 발생했을 때 발생하는 예외입니다. |
| [XbrlInstance](./xbrlinstance) | XBRL 인스턴스는 루트 요소에 xbrl 태그가 있는 XML 조각입니다. XBRL 인스턴스는 비즈니스 보고서 사실을 포함하며, 각 사실은 지원하는 DTS에 정의된 [`Concept`](../aspose.finance.xbrl/concept)와 대응됩니다. 또한 XBRL 인스턴스에는 사실을 해석하는 데 필요한 추가 정보를 제공하는 컨텍스트와 단위가 포함됩니다. |
| [XbrlInstanceCollection](./xbrlinstancecollection) | XBRL 인스턴스 컬렉션입니다. |
| [Xlink](./xlink) | 단순 링크, 확장 링크 등 XBRL의 모든 종류의 링크를 위한 추상 클래스입니다. |
## 열거형

| 열거형 | 설명 |
| --- | --- |
| [ArcUse](./arcuse) | 아크 사용 열거형입니다. |
| [ContextPeriodType](./contextperiodtype) | [`ContextPeriod`](../aspose.finance.xbrl/contextperiod) 유형 열거형입니다. |
| [ElementBalanceType](./elementbalancetype) | [`Concept`](../aspose.finance.xbrl/concept) 균형 유형 열거형입니다. |
| [ElementPeriodType](./elementperiodtype) | [`Concept`](../aspose.finance.xbrl/concept) 기간 유형 열거형입니다. |
| [ElementSubstitutionGroup](./elementsubstitutiongroup) | [`Concept`](../aspose.finance.xbrl/concept) 치환 유형 열거형입니다. |
| [ReferenceRole](./referencerole) | 참조 역할 열거형입니다. |
| [SaveFormat](./saveformat) |  |
| [UnitType](./unittype) | 단위 유형 열거형입니다. |
| [XbrlExceptionType](./xbrlexceptiontype) | 사용자 정의 예외 유형 코드를 나타냅니다. |
| [XlinkType](./xlinktype) | Xlink 유형 열거형입니다. |

<!-- 수정 금지: Aspose.Finance.dll용 xmldocmd에 의해 생성됨 -->
