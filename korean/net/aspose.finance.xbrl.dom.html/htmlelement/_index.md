---
title: "HTMLElement"
second_title: "Aspose.Finance for .NET API 참조"
description: "모든 HTML 요소 클래스는 이 클래스를 상속합니다. HTML 핵심 속성만 노출하는 요소는 이 클래스로 표현되며, 이러한 요소는 다음과 같습니다: 특별한 SUB SUP SPAN BDOfont TT I B U S STRIKE BIG SMALL phrase EM STRONG DFN CODE SAMP KBD VAR CITE ACRONYM ABBR list DD DTNOFRAMES NOSCRIPTADDRESS CENTERT."
type: docs
weight: 6860
url: /ko/net/aspose.finance.xbrl.dom.html/htmlelement/
---
## HTMLElement class

모든 HTML 요소 클래스는 이 클래스로부터 파생됩니다. HTML 핵심 속성만 노출하는 요소들은 이 클래스로 표현되며, 이러한 요소들은 다음과 같습니다: special: SUB, SUP, SPAN, BDO; font: TT, I, B, U, S, STRIKE, BIG, SMALL; phrase: EM, STRONG, DFN, CODE, SAMP, KBD, VAR, CITE, ACRONYM, ABBR; list: DD, DT, NOFRAMES, NOSCRIPT, ADDRESS, CENTER.

```csharp
public class HTMLElement : Element
```

## 속성

| 이름 | 설명 |
| --- | --- |
| [Attributes](../../aspose.finance.xbrl.dom/element/attributes) { get; } | 요소의 속성을 가져옵니다. |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | 이 노드의 절대 기본 URI를 가져오거나, 구현이 절대 URI를 얻을 수 없을 경우 null을 반환합니다. |
| [ChildElements](../../aspose.finance.xbrl.dom/element/childelements) { get; } | 요소의 자식 요소들을 가져옵니다. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | 자식 노드를 가져옵니다. |
| [ClassName](../../aspose.finance.xbrl.dom.html/htmlelement/classname) { get; set; } | 요소의 class 속성을 가져오거나 설정합니다. 이 속성은 많은 언어에서 노출되는 "class" 키워드와의 충돌 때문에 이름이 변경되었습니다. HTML 4.01의 class 속성 정의를 참조하십시오. |
| [Dir](../../aspose.finance.xbrl.dom.html/htmlelement/dir) { get; set; } | 방향성이 중립적인 텍스트의 기본 방향 및 표의 방향성을 가져오거나 설정합니다. HTML 4.01의 dir 속성 정의를 참조하십시오. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | 이 노드의 첫 번째 자식을 가져옵니다. 해당 노드가 없으면 null을 반환합니다. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | 이 노드에 자식이 있는지 여부를 가져옵니다. |
| [Id](../../aspose.finance.xbrl.dom.html/htmlelement/id) { get; set; } | 요소의 식별자를 가져오거나 설정합니다. HTML 4.01의 id 속성 정의를 참조하십시오. |
| [Lang](../../aspose.finance.xbrl.dom.html/htmlelement/lang) { get; set; } | RFC 1766에 정의된 언어 코드를 가져오거나 설정합니다. HTML 4.01의 lang 속성 정의를 참조하십시오. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | 이 노드의 마지막 자식을 가져옵니다. 해당 노드가 없으면 null을 반환합니다. |
| override [LocalName](../../aspose.finance.xbrl.dom/element/localname) { get; } | 요소의 로컬 이름을 가져옵니다. |
| override [NamespaceURI](../../aspose.finance.xbrl.dom/element/namespaceuri) { get; } | 요소의 네임스페이스 URI를 가져옵니다. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | 이 노드 바로 다음 노드를 가져옵니다. 해당 노드가 없으면 null을 반환합니다. |
| override [NodeName](../../aspose.finance.xbrl.dom/element/nodename) { get; } | 요소의 노드 이름을 가져옵니다. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | 노드 유형을 가져옵니다. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | 노드 유형에 따라 이 노드의 값을 가져오거나 설정합니다. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | 이 노드와 연결된 문서 객체를 가져옵니다. |
| [ParentElement](../../aspose.finance.xbrl.dom/element/parentelement) { get; } | 요소의 상위 요소를 가져옵니다. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | 상위 노드를 가져옵니다. |
| override [Prefix](../../aspose.finance.xbrl.dom/element/prefix) { get; } | 요소의 접두사를 가져옵니다. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | 이 노드 바로 앞에 있는 노드를 가져옵니다. 해당 노드가 없으면 null을 반환합니다. |
| override [TextContent](../../aspose.finance.xbrl.dom/element/textcontent) { get; set; } | 요소의 텍스트 내용을 가져옵니다. |
| [Title](../../aspose.finance.xbrl.dom.html/htmlelement/title) { get; set; } | 요소의 권고 제목을 가져오거나 설정합니다. HTML 4.01의 title 속성 정의를 참조하십시오. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | newChild 노드를 이 노드의 자식 목록 끝에 추가합니다. |
| [GetAttribute](../../aspose.finance.xbrl.dom/element/getattribute)(string) | 이름으로 속성 값을 가져옵니다. |
| [GetAttributeNS](../../aspose.finance.xbrl.dom/element/getattributens)(string, string) | 지역 이름과 네임스페이스 URI로 속성 값을 가져옵니다. |
| [HasAttribute](../../aspose.finance.xbrl.dom/element/hasattribute)(string) | 주어진 이름의 속성이 이 요소에 지정되어 있거나 기본값을 가지고 있으면 true를 반환하고, 그렇지 않으면 false를 반환합니다. |
| [HasAttributeNS](../../aspose.finance.xbrl.dom/element/hasattributens)(string, string) | 주어진 지역 이름과 네임스페이스 URI의 속성이 이 요소에 지정되어 있거나 기본값을 가지고 있으면 true를 반환하고, 그렇지 않으면 false를 반환합니다. |
| [RemoveAttribute](../../aspose.finance.xbrl.dom/element/removeattribute)(string) | 이름으로 속성을 제거합니다. |
| [RemoveAttributeNS](../../aspose.finance.xbrl.dom/element/removeattributens)(string, string) | 지역 이름과 네임스페이스 URI로 속성을 제거합니다. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | old child 로 지정된 자식 노드를 자식 목록에서 제거합니다. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | 자식 목록에서 old child 노드를 new child 로 교체하고, 이전 child 노드를 반환합니다. |
| [SetAttribute](../../aspose.finance.xbrl.dom/element/setattribute)(string, string) | 새 속성을 추가합니다. 해당 이름의 속성이 이미 요소에 존재하면, 그 값이 value 매개변수의 값으로 변경됩니다. |
| [SetAttributeNS](../../aspose.finance.xbrl.dom/element/setattributens)(string, string, string) | 새 속성을 추가합니다. 동일한 지역 이름과 네임스페이스 URI를 가진 속성이 이미 요소에 존재하면, 그 접두사가 qualifiedName의 접두사 부분으로 변경되고, 값이 value 매개변수의 값으로 변경됩니다. |

### 또 보기

* class [Element](../../aspose.finance.xbrl.dom/element)
* namespace [Aspose.Finance.Xbrl.Dom.Html](../../aspose.finance.xbrl.dom.html)
* assembly [Aspose.Finance](../../)

<!-- 수정 금지: Aspose.Finance.dll용 xmldocmd에 의해 생성됨 -->
