---
title: "Document"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "Document は、インライン XBRL ドキュメント全体を表します。概念的にはドキュメントツリーのルートであり、ドキュメントのデータへの主要なアクセス手段を提供します。"
type: docs
weight: 6690
url: /ja/net/aspose.finance.xbrl.dom/document/
---
## Document class

Document はインライン xbrl ドキュメント全体を表します。概念的にはドキュメントツリーのルートであり、ドキュメントのデータへの主要なアクセス手段を提供します。

```csharp
public class Document : Node
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Document](document)() | デフォルトコンストラクタです。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | このノードの絶対ベースURIを取得します。実装が絶対URIを取得できなかった場合は null が返されます。 |
| [CharacterSet](../../aspose.finance.xbrl.dom/document/characterset) { get; } | ドキュメントのエンコーディングを取得します。 |
| [ChildElements](../../aspose.finance.xbrl.dom/document/childelements) { get; } | 子要素を取得します。 |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | 子ノードを取得します。 |
| [ContentType](../../aspose.finance.xbrl.dom/document/contenttype) { get; } | ドキュメントのコンテンツタイプを取得します。 |
| [DocumentElement](../../aspose.finance.xbrl.dom/document/documentelement) { get; } | これは、ドキュメントのドキュメント要素である子ノードへ直接アクセスできる便利な属性です。 |
| [DocumentURI](../../aspose.finance.xbrl.dom/document/documenturi) { get; } | ドキュメントの URI を取得します。 |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | このノードの最初の子ノードを取得します。そのようなノードが存在しない場合、null が返されます。 |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | このノードに子があるかどうかを取得します。 |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | このノードの最後の子ノードを取得します。そのようなノードが存在しない場合、null が返されます。 |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | このノードの修飾名のローカル部分を取得します。 |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | このノードの名前空間 URI を取得します。 |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | このノードの直後のノードを取得します。そのようなノードが存在しない場合、null が返されます。 |
| override [NodeName](../../aspose.finance.xbrl.dom/document/nodename) { get; } | ドキュメントのノード名を取得します。 |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | ノードの種類を取得します。 |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | このノードのタイプに応じて、値を取得または設定します。 |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | このノードに関連付けられたドキュメントオブジェクトを取得します。 |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | 親ノードを取得します。 |
| virtual [Prefix](../../aspose.finance.xbrl.dom/node/prefix) { get; set; } | このノードの名前空間プレフィックスを取得または設定します。 |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | このノードの直前にあるノードを取得します。該当するノードがない場合、null を返します。 |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | このノードとその子孫のテキストコンテンツを取得または設定します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | このノードの子ノードリストの末尾にノード newChild を追加します。 |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | old child で示された子ノードを子ノードリストから削除します。 |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | 子ノードリスト内の子ノード old child を new child に置き換え、古い子ノードを返します。 |

### 参照

* class [Node](../node)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
