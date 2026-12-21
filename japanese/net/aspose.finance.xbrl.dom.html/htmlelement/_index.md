---
title: "HTMLElement"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "すべての HTML 要素クラスはこのクラスから派生します。HTML の基本属性のみを公開する要素はこのクラスで表され、これらの要素は以下の通りです special SUB SUP SPAN BDOfont TT I B U S STRIKE BIG SMALL phrase EM STRONG DFN CODE SAMP KBD VAR CITE ACRONYM ABBR list DD DTNOFRAMES NOSCRIPTADDRESS CENTERT."
type: docs
weight: 6860
url: /ja/net/aspose.finance.xbrl.dom.html/htmlelement/
---
## HTMLElement class

すべての HTML 要素クラスはこのクラスから派生します。HTML のコア属性のみを公開する要素はこのクラスで表され、該当する要素は以下の通りです: special: SUB, SUP, SPAN, BDOfont: TT, I, B, U, S, STRIKE, BIG, SMALL phrase: EM, STRONG, DFN, CODE, SAMP, KBD, VAR, CITE, ACRONYM, ABBR list: DD, DTNOFRAMES, NOSCRIPTADDRESS, CENTERT.

```csharp
public class HTMLElement : Element
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Attributes](../../aspose.finance.xbrl.dom/element/attributes) { get; } | 要素の属性を取得します。 |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | このノードの絶対ベースURIを取得します。実装が絶対URIを取得できなかった場合は null が返されます。 |
| [ChildElements](../../aspose.finance.xbrl.dom/element/childelements) { get; } | 要素の子要素を取得します。 |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | 子ノードを取得します。 |
| [ClassName](../../aspose.finance.xbrl.dom.html/htmlelement/classname) { get; set; } | 要素の class 属性を取得または設定します。この属性は、多くの言語で公開されている "class" キーワードとの競合のため名前が変更されました。HTML 4.01 の class 属性の定義を参照してください。 |
| [Dir](../../aspose.finance.xbrl.dom.html/htmlelement/dir) { get; set; } | 方向性が中立なテキストの基本方向とテーブルの方向性を取得または設定します。HTML 4.01 の dir 属性の定義を参照してください。 |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | このノードの最初の子ノードを取得します。そのようなノードが存在しない場合、null が返されます。 |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | このノードに子があるかどうかを取得します。 |
| [Id](../../aspose.finance.xbrl.dom.html/htmlelement/id) { get; set; } | 要素の識別子を取得または設定します。HTML 4.01 の id 属性の定義を参照してください。 |
| [Lang](../../aspose.finance.xbrl.dom.html/htmlelement/lang) { get; set; } | RFC 1766 で定義された言語コードを取得または設定します。HTML 4.01 の lang 属性の定義を参照してください。 |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | このノードの最後の子ノードを取得します。そのようなノードが存在しない場合、null が返されます。 |
| override [LocalName](../../aspose.finance.xbrl.dom/element/localname) { get; } | 要素のローカル名を取得します。 |
| override [NamespaceURI](../../aspose.finance.xbrl.dom/element/namespaceuri) { get; } | 要素の名前空間URIを取得します。 |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | このノードの直後のノードを取得します。そのようなノードが存在しない場合、null が返されます。 |
| override [NodeName](../../aspose.finance.xbrl.dom/element/nodename) { get; } | 要素のノード名を取得します。 |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | ノードの種類を取得します。 |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | このノードのタイプに応じて、値を取得または設定します。 |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | このノードに関連付けられたドキュメントオブジェクトを取得します。 |
| [ParentElement](../../aspose.finance.xbrl.dom/element/parentelement) { get; } | 要素の親要素を取得します。 |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | 親ノードを取得します。 |
| override [Prefix](../../aspose.finance.xbrl.dom/element/prefix) { get; } | 要素のプレフィックスを取得します。 |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | このノードの直前にあるノードを取得します。該当するノードがない場合、null を返します。 |
| override [TextContent](../../aspose.finance.xbrl.dom/element/textcontent) { get; set; } | 要素のテキスト内容を取得します。 |
| [Title](../../aspose.finance.xbrl.dom.html/htmlelement/title) { get; set; } | 要素の補助的なタイトルを取得または設定します。HTML 4.01 の title 属性の定義を参照してください。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | このノードの子ノードリストの末尾にノード newChild を追加します。 |
| [GetAttribute](../../aspose.finance.xbrl.dom/element/getattribute)(string) | 名前で属性値を取得します。 |
| [GetAttributeNS](../../aspose.finance.xbrl.dom/element/getattributens)(string, string) | ローカル名と名前空間 URI で属性値を取得します。 |
| [HasAttribute](../../aspose.finance.xbrl.dom/element/hasattribute)(string) | 指定された名前の属性がこの要素に設定されているか、デフォルト値を持つ場合は true を返し、そうでない場合は false を返します。 |
| [HasAttributeNS](../../aspose.finance.xbrl.dom/element/hasattributens)(string, string) | 指定されたローカル名と名前空間 URI の属性がこの要素に設定されているか、デフォルト値を持つ場合は true を返し、そうでない場合は false を返します。 |
| [RemoveAttribute](../../aspose.finance.xbrl.dom/element/removeattribute)(string) | 名前で属性を削除します。 |
| [RemoveAttributeNS](../../aspose.finance.xbrl.dom/element/removeattributens)(string, string) | ローカル名と名前空間 URI で属性を削除します。 |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | old child で示された子ノードを子ノードリストから削除します。 |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | 子ノードリスト内の子ノード old child を new child に置き換え、古い子ノードを返します。 |
| [SetAttribute](../../aspose.finance.xbrl.dom/element/setattribute)(string, string) | 新しい属性を追加します。その名前の属性が要素に既に存在する場合、その値は value パラメータの値に変更されます。 |
| [SetAttributeNS](../../aspose.finance.xbrl.dom/element/setattributens)(string, string, string) | 新しい属性を追加します。同じローカル名と名前空間 URI の属性が要素に既に存在する場合、そのプレフィックスは qualifiedName のプレフィックス部分に変更され、値は value パラメータの値に変更されます。 |

### 参照

* class [Element](../../aspose.finance.xbrl.dom/element)
* namespace [Aspose.Finance.Xbrl.Dom.Html](../../aspose.finance.xbrl.dom.html)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
