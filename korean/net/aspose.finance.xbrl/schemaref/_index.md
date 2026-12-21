---
title: "SchemaRef"
second_title: "Aspose.Finance for .NET API 참조"
description: "이 클래스는 XBRL 인스턴스를 지원하는 DTS의 일부가 되는 분류 체계 스키마에 대한 참조입니다."
type: docs
weight: 8060
url: /ko/net/aspose.finance.xbrl/schemaref/
---
## SchemaRef class

이 클래스는 XBRL 인스턴스를 지원하는 DTS의 일부가 되는 분류 체계 스키마에 대한 참조입니다.

```csharp
public class SchemaRef : SimpleLink
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [Actuate](../../aspose.finance.xbrl/simplelink/actuate) { get; set; } | 단순 링크 actuate 속성을 가져오거나 설정합니다. |
| [Arcrole](../../aspose.finance.xbrl/simplelink/arcrole) { get; set; } | 단순 링크 arcrole을 가져오거나 설정합니다. |
| [ArcroleTypes](../../aspose.finance.xbrl/schemaref/arcroletypes) { get; set; } | 스키마 내의 [`ArcroleType`](../arcroletype) 객체 컬렉션을 가져옵니다. |
| [ChildSchemas](../../aspose.finance.xbrl/schemaref/childschemas) { get; } | 자식 스키마를 가져옵니다. |
| [Concepts](../../aspose.finance.xbrl/schemaref/concepts) { get; } | 스키마에 정의된 [`Concept`](../concept) 컬렉션을 가져옵니다. |
| [Href](../../aspose.finance.xbrl/simplelink/href) { get; set; } | 단순 링크 href URI를 가져오거나 설정합니다. |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/schemaref/linkbaserefcollection) { get; } | 스키마 내의 [`LinkbaseRefCollection`](./linkbaserefcollection)를 가져옵니다. |
| [NamespacePrefix](../../aspose.finance.xbrl/schemaref/namespaceprefix) { get; set; } | XBRL 인스턴스의 스키마에 대한 네임스페이스 접두사를 가져오거나 설정합니다. |
| [NamespaceUri](../../aspose.finance.xbrl/schemaref/namespaceuri) { get; set; } | XBRL 인스턴스에서 스키마의 네임스페이스 URI를 가져오거나 설정합니다. |
| [Role](../../aspose.finance.xbrl/simplelink/role) { get; set; } | 단순 링크 role을 가져오거나 설정합니다. |
| [RoleTypes](../../aspose.finance.xbrl/schemaref/roletypes) { get; set; } | 스키마에 있는 [`RoleType`](../roletype) 객체들의 컬렉션을 가져옵니다. |
| [Show](../../aspose.finance.xbrl/simplelink/show) { get; set; } | 단순 링크 show 속성을 가져오거나 설정합니다. |
| [TargetNamespace](../../aspose.finance.xbrl/schemaref/targetnamespace) { get; set; } | 스키마의 대상 네임스페이스를 가져오거나 설정합니다. |
| [Title](../../aspose.finance.xbrl/simplelink/title) { get; set; } | 단순 링크 title을 가져오거나 설정합니다. |
| [Type](../../aspose.finance.xbrl/xlink/type) { get; } | 링크 유형을 가져옵니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/schemaref/getarcroletypebyuri)(string) | 지정된 URI를 가진 ArcroleType을 가져옵니다. |
| [GetConceptById](../../aspose.finance.xbrl/schemaref/getconceptbyid)(string) | 지정된 ID를 가진 개념을 가져옵니다. |
| [GetConceptByLoc](../../aspose.finance.xbrl/schemaref/getconceptbyloc)(Loc) | 로케이터를 통해 개념을 가져옵니다. |
| [GetConceptByName](../../aspose.finance.xbrl/schemaref/getconceptbyname)(string) | 지정된 이름을 가진 개념을 가져옵니다. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/schemaref/getroletypebyuri)(string) | 지정된 URI를 가진 RoleType을 가져옵니다. |

### 또 보기

* class [SimpleLink](../simplelink)
* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- 수정 금지: Aspose.Finance.dll용 xmldocmd에 의해 생성됨 -->
