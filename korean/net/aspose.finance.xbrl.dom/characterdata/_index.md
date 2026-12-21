---
title: "CharacterData"
second_title: "Aspose.Finance for .NET API 참조"
description: "CharacterData는 Node를 확장하여 DOM에서 문자 데이터를 액세스하기 위한 일련의 속성과 메서드를 제공합니다."
type: docs
weight: 6670
url: /ko/net/aspose.finance.xbrl.dom/characterdata/
---
## CharacterData class

CharacterData는 Node를 확장하여 DOM에서 문자 데이터를 액세스하기 위한 일련의 속성과 메서드를 제공합니다.

```csharp
public abstract class CharacterData : Node
```

## 속성

| 이름 | 설명 |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | 이 노드의 절대 기본 URI를 가져오거나, 구현이 절대 URI를 얻을 수 없을 경우 null을 반환합니다. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | 자식 노드를 가져옵니다. |
| [Data](../../aspose.finance.xbrl.dom/characterdata/data) { get; set; } | 이 인터페이스를 구현하는 노드의 문자 데이터를 가져오거나 설정합니다. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | 이 노드의 첫 번째 자식을 가져옵니다. 해당 노드가 없으면 null을 반환합니다. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | 이 노드에 자식이 있는지 여부를 가져옵니다. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | 이 노드의 마지막 자식을 가져옵니다. 해당 노드가 없으면 null을 반환합니다. |
| [Length](../../aspose.finance.xbrl.dom/characterdata/length) { get; } | 데이터를 통해 사용할 수 있는 16비트 단위의 개수를 가져옵니다. 이 값은 0일 수 있으며, 즉 CharacterData 노드는 비어 있을 수 있습니다. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | 이 노드의 한정된 이름 중 로컬 부분을 가져옵니다. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | 이 노드의 네임스페이스 URI를 가져옵니다. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | 이 노드 바로 다음 노드를 가져옵니다. 해당 노드가 없으면 null을 반환합니다. |
| abstract [NodeName](../../aspose.finance.xbrl.dom/node/nodename) { get; } | 노드 유형에 따라 노드 이름을 가져옵니다. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | 노드 유형을 가져옵니다. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | 노드 유형에 따라 이 노드의 값을 가져오거나 설정합니다. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | 이 노드와 연결된 문서 객체를 가져옵니다. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | 상위 노드를 가져옵니다. |
| virtual [Prefix](../../aspose.finance.xbrl.dom/node/prefix) { get; set; } | 이 노드의 네임스페이스 접두사를 가져오거나 설정합니다. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | 이 노드 바로 앞에 있는 노드를 가져옵니다. 해당 노드가 없으면 null을 반환합니다. |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | 이 노드와 그 하위 노드들의 텍스트 내용을 가져오거나 설정합니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | newChild 노드를 이 노드의 자식 목록 끝에 추가합니다. |
| virtual [AppendData](../../aspose.finance.xbrl.dom/characterdata/appenddata)(string) | 문자 데이터의 끝에 문자열을 추가합니다. |
| virtual [DeleteData](../../aspose.finance.xbrl.dom/characterdata/deletedata)(int, int) | 노드에서 일정 범위의 콘텐츠를 제거합니다. |
| virtual [InsertData](../../aspose.finance.xbrl.dom/characterdata/insertdata)(int, string) | 지정된 오프셋에 문자열을 삽입합니다. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | old child 로 지정된 자식 노드를 자식 목록에서 제거합니다. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | 자식 목록에서 old child 노드를 new child 로 교체하고, 이전 child 노드를 반환합니다. |
| virtual [ReplaceData](../../aspose.finance.xbrl.dom/characterdata/replacedata)(int, int, string) | 지정된 오프셋부터 시작하는 문자를 지정된 문자열로 교체합니다. |
| virtual [Substring](../../aspose.finance.xbrl.dom/characterdata/substring)(int, int) | 노드에서 데이터 범위를 추출합니다. |

### 또 보기

* class [Node](../node)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- 수정 금지: Aspose.Finance.dll용 xmldocmd에 의해 생성됨 -->
