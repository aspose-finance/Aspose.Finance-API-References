---
title: "ProcessingInstruction"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "このクラスは、XML で使用される処理命令を表し、ドキュメントのテキスト内にプロセッサ固有の情報を保持するためのものです。"
type: docs
weight: 7480
url: /ja/net/aspose.finance.xbrl.dom/processinginstruction/
---
## ProcessingInstruction class

このクラスは「処理指示」を表します。XML では、ドキュメントのテキスト内にプロセッサ固有の情報を保持するために使用されます。

```csharp
public class ProcessingInstruction : CharacterData
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | このノードの絶対ベースURIを取得します。実装が絶対URIを取得できなかった場合は null が返されます。 |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | 子ノードを取得します。 |
| [Data](../../aspose.finance.xbrl.dom/characterdata/data) { get; set; } | このインターフェイスを実装するノードの文字データを取得または設定します。 |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | このノードの最初の子ノードを取得します。そのようなノードが存在しない場合、null が返されます。 |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | このノードに子があるかどうかを取得します。 |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | このノードの最後の子ノードを取得します。そのようなノードが存在しない場合、null が返されます。 |
| [Length](../../aspose.finance.xbrl.dom/characterdata/length) { get; } | データを通じて利用可能な 16 ビット単位の数を取得します。これは 0 の値になることがあり、つまり CharacterData ノードは空である可能性があります。 |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | このノードの修飾名のローカル部分を取得します。 |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | このノードの名前空間 URI を取得します。 |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | このノードの直後のノードを取得します。そのようなノードが存在しない場合、null が返されます。 |
| override [NodeName](../../aspose.finance.xbrl.dom/processinginstruction/nodename) { get; } | この処理命令の名前を取得します。 |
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
| virtual [AppendData](../../aspose.finance.xbrl.dom/characterdata/appenddata)(string) | ノードの文字データの末尾に文字列を追加します。 |
| virtual [DeleteData](../../aspose.finance.xbrl.dom/characterdata/deletedata)(int, int) | ノードからコンテンツの範囲を削除します。 |
| virtual [InsertData](../../aspose.finance.xbrl.dom/characterdata/insertdata)(int, string) | 指定されたオフセットに文字列を挿入します。 |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | old child で示された子ノードを子ノードリストから削除します。 |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | 子ノードリスト内の子ノード old child を new child に置き換え、古い子ノードを返します。 |
| virtual [ReplaceData](../../aspose.finance.xbrl.dom/characterdata/replacedata)(int, int, string) | 指定されたオフセットから始まる文字を、指定された文字列に置き換えます。 |
| virtual [Substring](../../aspose.finance.xbrl.dom/characterdata/substring)(int, int) | ノードからデータの範囲を抽出します。 |

### 参照

* class [CharacterData](../characterdata)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
