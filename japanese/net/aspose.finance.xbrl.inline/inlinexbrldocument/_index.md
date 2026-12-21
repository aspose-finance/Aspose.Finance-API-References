---
title: "InlineXbrlDocument"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "インライン XBRL ドキュメントです。"
type: docs
weight: 7790
url: /ja/net/aspose.finance.xbrl.inline/inlinexbrldocument/
---
## InlineXbrlDocument class

インライン XBRL ドキュメントです。

```csharp
public class InlineXbrlDocument : Document
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [InlineXbrlDocument](inlinexbrldocument#constructor)(string) | 新しい [`InlineXbrlDocument`](../inlinexbrldocument) クラスのインスタンスを初期化し、ファイルを開きます。 |
| [InlineXbrlDocument](inlinexbrldocument#constructor_1)(string, LoadOptions) | 新しい [`InlineXbrlDocument`](../inlinexbrldocument) クラスのインスタンスを初期化し、ファイルを開きます。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl.inline/inlinexbrldocument/arcrolereferences) { get; } | インライン XBRL ドキュメント内の [`ArcroleReference`](../../aspose.finance.xbrl/arcrolereference) コレクションを取得します。 |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | このノードの絶対ベースURIを取得します。実装が絶対URIを取得できなかった場合は null が返されます。 |
| [CharacterSet](../../aspose.finance.xbrl.dom/document/characterset) { get; } | ドキュメントのエンコーディングを取得します。 |
| [ChildElements](../../aspose.finance.xbrl.dom/document/childelements) { get; } | 子要素を取得します。 |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | 子ノードを取得します。 |
| [ContentType](../../aspose.finance.xbrl.dom/document/contenttype) { get; } | ドキュメントのコンテンツタイプを取得します。 |
| [Contexts](../../aspose.finance.xbrl.inline/inlinexbrldocument/contexts) { get; } | インライン XBRL ドキュメント内の [`Context`](../../aspose.finance.xbrl/context) コレクションを取得します。 |
| [Continuations](../../aspose.finance.xbrl.inline/inlinexbrldocument/continuations) { get; } | インライン XBRL ドキュメント内の [`InlineContinuation`](../inlinecontinuation) コレクションを取得します。 |
| [DocumentElement](../../aspose.finance.xbrl.dom/document/documentelement) { get; } | これは、ドキュメントのドキュメント要素である子ノードへ直接アクセスできる便利な属性です。 |
| [DocumentURI](../../aspose.finance.xbrl.dom/document/documenturi) { get; } | ドキュメントの URI を取得します。 |
| [Facts](../../aspose.finance.xbrl.inline/inlinexbrldocument/facts) { get; } | インライン XBRL ドキュメント内の [`InlineFact`](../inlinefact) コレクションを取得します。 |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | このノードの最初の子ノードを取得します。そのようなノードが存在しない場合、null が返されます。 |
| [Footnotes](../../aspose.finance.xbrl.inline/inlinexbrldocument/footnotes) { get; } | インライン XBRL ドキュメント内の [`InlineFootnote`](../inlinefootnote) コレクションを取得します。 |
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
| [References](../../aspose.finance.xbrl.inline/inlinexbrldocument/references) { get; } | インライン XBRL ドキュメント内の [`InlineReferences`](../inlinereferences) を取得します。 |
| [Relationships](../../aspose.finance.xbrl.inline/inlinexbrldocument/relationships) { get; } | インライン XBRL ドキュメント内の [`InlineRelationship`](../inlinerelationship) コレクションを取得します。 |
| [RoleReferences](../../aspose.finance.xbrl.inline/inlinexbrldocument/rolereferences) { get; } | インライン XBRL ドキュメント内の [`RoleReference`](../../aspose.finance.xbrl/rolereference) コレクションを取得します。 |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | このノードとその子孫のテキストコンテンツを取得または設定します。 |
| [Units](../../aspose.finance.xbrl.inline/inlinexbrldocument/units) { get; } | インライン XBRL ドキュメント内の [`Unit`](../../aspose.finance.xbrl/unit) コレクションを取得します。 |
| [ValidationErrors](../../aspose.finance.xbrl.inline/inlinexbrldocument/validationerrors) { get; set; } | インライン XBRL ドキュメント内の [`ValidationError`](../../aspose.finance.xbrl.validator/validationerror) コレクションを取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | このノードの子ノードリストの末尾にノード newChild を追加します。 |
| [CreateHtmlElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createhtmlelement)(string, string) | Html 要素を作成します。 |
| [CreateInlineXbrlElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createinlinexbrlelement)(string, string) | インライン XBRL 要素を作成します。 |
| [CreateXbrlInstanceElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createxbrlinstanceelement)(string, string) | xbrl インスタンス要素を作成します。 |
| [CreateXbrlLinkbaseElement](../../aspose.finance.xbrl.inline/inlinexbrldocument/createxbrllinkbaseelement)(string, string) | xbrl リンクベース要素を作成します。 |
| [ExportToXbrl](../../aspose.finance.xbrl.inline/inlinexbrldocument/exporttoxbrl#exporttoxbrl)() | XbrlDocument オブジェクトにエクスポートします。 |
| [ExportToXbrl](../../aspose.finance.xbrl.inline/inlinexbrldocument/exporttoxbrl#exporttoxbrl_1)(Stream) | xbrl ストリームにエクスポートします。 |
| [ExportToXbrl](../../aspose.finance.xbrl.inline/inlinexbrldocument/exporttoxbrl#exporttoxbrl_2)(string) | xbrl ファイルにエクスポートします。 |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl.inline/inlinexbrldocument/getarcroletypebyuri)(string) | 指定された URI を持つ ArcroleType を取得します。 |
| [GetConceptById](../../aspose.finance.xbrl.inline/inlinexbrldocument/getconceptbyid)(string) | 指定された ID を持つコンテキストを取得します。 |
| [GetConceptByLoc](../../aspose.finance.xbrl.inline/inlinexbrldocument/getconceptbyloc)(Loc) | ロケーターで概念を取得します。 |
| [GetConceptByName](../../aspose.finance.xbrl.inline/inlinexbrldocument/getconceptbyname)(string) | 指定された名前を持つ概念を取得します。 |
| [GetContextById](../../aspose.finance.xbrl.inline/inlinexbrldocument/getcontextbyid)(string) | 指定された ID を持つコンテキストを取得します。 |
| [GetContinuationChainByContinuationReference](../../aspose.finance.xbrl.inline/inlinexbrldocument/getcontinuationchainbycontinuationreference)(string) | 継続参照に従って継続チェーンを取得します。 |
| [GetRoleTypeByURI](../../aspose.finance.xbrl.inline/inlinexbrldocument/getroletypebyuri)(string) | 指定された URI を持つ RoleType を取得します。 |
| [GetUnitById](../../aspose.finance.xbrl.inline/inlinexbrldocument/getunitbyid)(string) | 指定された ID を持つユニットを取得します。 |
| [IsValid](../../aspose.finance.xbrl.inline/inlinexbrldocument/isvalid)() | この inlince XBRL ドキュメントが有効かどうかをチェックします。 |
| [RefreshInlineXbrlObjects](../../aspose.finance.xbrl.inline/inlinexbrldocument/refreshinlinexbrlobjects)() | DOM ツリーで Inline Xbrl 要素を追加、更新、削除する場合は、このメソッドを呼び出してインライン XBRL オブジェクトをリフレッシュする必要があります。 |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | old child で示された子ノードを子ノードリストから削除します。 |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | 子ノードリスト内の子ノード old child を new child に置き換え、古い子ノードを返します。 |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save)(Stream) | インライン XBRL ファイルを作成し、ストリームに保存します。 |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save_2)(string) | インライン XBRL ファイルを作成し、ディスクに保存します。 |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save_1)(Stream, SaveOptions) | インライン XBRL ファイルを作成し、ストリームに保存します。 |
| [Save](../../aspose.finance.xbrl.inline/inlinexbrldocument/save#save_3)(string, SaveOptions) | インライン XBRL ファイルを作成し、ディスクに保存します。 |
| [Validate](../../aspose.finance.xbrl.inline/inlinexbrldocument/validate)() | このインライン XBRL ドキュメントを検証します。 |

### 参照

* class [Document](../../aspose.finance.xbrl.dom/document)
* namespace [Aspose.Finance.Xbrl.Inline](../../aspose.finance.xbrl.inline)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
