---
title: "XbrlInstance"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "XBRL インスタンスは、ルート要素が xbrl タグを持つ XML フラグメントです。XBRL インスタンスは、ビジネスレポートのファクトを含み、各ファクトはサポートする DTS で定義された Concept に対応します。XBRL インスタンスは、ファクトを解釈するために必要な追加情報を提供するコンテキストと単位も含みます。"
type: docs
weight: 8250
url: /ja/net/aspose.finance.xbrl/xbrlinstance/
---
## XbrlInstance class

XBRL インスタンスは、ルート要素が xbrl タグを持つ XML フラグメントです。XBRL インスタンスは、ビジネスレポートのファクトを含み、各ファクトはサポートする DTS で定義された [`Concept`](../concept) に対応します。XBRL インスタンスは、ファクトを解釈するために必要な追加情報を提供するコンテキストと単位も含みます。

```csharp
public class XbrlInstance
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl/xbrlinstance/arcrolereferences) { get; set; } | XBRL インスタンス内の [`ArcroleReference`](../arcrolereference) オブジェクトのコレクションを取得または設定します。 |
| [Contexts](../../aspose.finance.xbrl/xbrlinstance/contexts) { get; set; } | XBRL インスタンス内の [`Context`](../context) オブジェクトのコレクションを取得または設定します。 |
| [Facts](../../aspose.finance.xbrl/xbrlinstance/facts) { get; } | XBRL インスタンス内の [`Fact`](../fact) オブジェクトのコレクションを取得します。 |
| [FootnoteLinks](../../aspose.finance.xbrl/xbrlinstance/footnotelinks) { get; set; } | XBRL インスタンス内の [`FootnoteLink`](../footnotelink) オブジェクトのコレクションを取得または設定します。 |
| [Items](../../aspose.finance.xbrl/xbrlinstance/items) { get; } | XBRL インスタンス内の [`Item`](../item) オブジェクトのコレクションを取得します。 |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/xbrlinstance/linkbaserefcollection) { get; } | [`XbrlInstance`](../xbrlinstance) の中の [`LinkbaseRefCollection`](./linkbaserefcollection) を取得します。 |
| [RoleReferences](../../aspose.finance.xbrl/xbrlinstance/rolereferences) { get; set; } | XBRL インスタンス内の [`RoleReference`](../rolereference) オブジェクトのコレクションを取得または設定します。 |
| [SchemaLocation](../../aspose.finance.xbrl/xbrlinstance/schemalocation) { get; set; } | スキーマの場所を取得または設定します。 |
| [SchemaRefs](../../aspose.finance.xbrl/xbrlinstance/schemarefs) { get; } | SchemaRef コレクションを取得します。 |
| [Units](../../aspose.finance.xbrl/xbrlinstance/units) { get; set; } | XBRL インスタンス内の [`Unit`](../unit) オブジェクトのコレクションを取得または設定します。 |
| [ValidationErrors](../../aspose.finance.xbrl/xbrlinstance/validationerrors) { get; } | 検証エラーのコレクションを取得します。 |
| [XbrlDocument](../../aspose.finance.xbrl/xbrlinstance/xbrldocument) { get; } | このインスタンスを含む [`XbrlDocument`](./xbrldocument) を取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [CreateElement](../../aspose.finance.xbrl/xbrlinstance/createelement)(string, string, string) | 新しい要素を作成します。 |
| [GetAllLinkbaseRefCollections](../../aspose.finance.xbrl/xbrlinstance/getalllinkbaserefcollections)() | XBRL インスタンスおよびスキーマ参照内のすべての linkbase 参照コレクションを取得します。 |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getarcroletypebyuri)(string) | 指定された URI を持つ ArcroleType を取得します。 |
| [GetConceptById](../../aspose.finance.xbrl/xbrlinstance/getconceptbyid)(string) | 指定された ID を持つ概念を取得します。 |
| [GetConceptByLoc](../../aspose.finance.xbrl/xbrlinstance/getconceptbyloc)(Loc) | ロケーターで概念を取得します。 |
| [GetConceptByName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyname)(string) | 指定された名前を持つ概念を取得します。 |
| [GetConceptByUriAndName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyuriandname)(string, string) | 指定された URI と名前を持つ概念を取得します。 |
| [GetContextById](../../aspose.finance.xbrl/xbrlinstance/getcontextbyid)(string) | 指定された ID を持つコンテキストを取得します。 |
| [GetPresentationLinks](../../aspose.finance.xbrl/xbrlinstance/getpresentationlinks)(string, string) | XBRL インスタンス内のプレゼンテーションリンクを取得します。 |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getroletypebyuri)(string) | 指定された URI を持つ RoleType を取得します。 |
| [GetUnitById](../../aspose.finance.xbrl/xbrlinstance/getunitbyid)(string) | 指定された ID を持つユニットを取得します。 |
| [IsValid](../../aspose.finance.xbrl/xbrlinstance/isvalid)() | この XBRL インスタンスが有効かどうかをチェックします。 |
| [Validate](../../aspose.finance.xbrl/xbrlinstance/validate)() | この XBRL インスタンスを検証します。 |

### 参照

* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
