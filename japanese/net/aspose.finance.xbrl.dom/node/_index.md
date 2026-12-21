---
title: "Node"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "Node クラスはドキュメントオブジェクトモデル全体の主要なデータ型です。ドキュメントツリー内の単一ノードを表します。"
type: docs
weight: 7460
url: /ja/net/aspose.finance.xbrl.dom/node/
---
## Node class

Node クラスはドキュメントオブジェクトモデル全体の主要なデータ型です。ドキュメントツリー内の単一ノードを表します。

```csharp
public abstract class Node
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | このノードの絶対ベースURIを取得します。実装が絶対URIを取得できなかった場合は null が返されます。 |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | 子ノードを取得します。 |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | このノードの最初の子ノードを取得します。そのようなノードが存在しない場合、null が返されます。 |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | このノードに子があるかどうかを取得します。 |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | このノードの最後の子ノードを取得します。そのようなノードが存在しない場合、null が返されます。 |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | このノードの修飾名のローカル部分を取得します。 |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | このノードの名前空間 URI を取得します。 |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | このノードの直後のノードを取得します。そのようなノードが存在しない場合、null が返されます。 |
| abstract [NodeName](../../aspose.finance.xbrl.dom/node/nodename) { get; } | タイプに応じてノード名を取得します。 |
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

## Fields

| 名前 | 説明 |
| --- | --- |
| const [COMMENT_NODE](../../aspose.finance.xbrl.dom/node/comment_node) | コメントノードタイプ。 |
| const [DOCUMENT_NODE](../../aspose.finance.xbrl.dom/node/document_node) | ドキュメントノードタイプ。 |
| const [DOCUMENT_TYPE_NODE](../../aspose.finance.xbrl.dom/node/document_type_node) | ドキュメントタイプノードタイプ。 |
| const [ELEMENT_NODE](../../aspose.finance.xbrl.dom/node/element_node) | エレメントノードタイプ。 |
| const [PROCESSING_INSTRUCTION_NODE](../../aspose.finance.xbrl.dom/node/processing_instruction_node) | 処理命令ノードタイプ。 |
| const [TEXT_NODE](../../aspose.finance.xbrl.dom/node/text_node) | テキストノードタイプ。 |

### 参照

* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
