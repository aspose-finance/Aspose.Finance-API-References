---
title: "SchemaRef"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "このクラスは、XBRL インスタンスをサポートする DTS の一部となるタクソノミースキーマへの参照です。"
type: docs
weight: 8060
url: /ja/net/aspose.finance.xbrl/schemaref/
---
## SchemaRef class

このクラスは、XBRL インスタンスをサポートする DTS の一部となるタクソノミースキーマへの参照です。

```csharp
public class SchemaRef : SimpleLink
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Actuate](../../aspose.finance.xbrl/simplelink/actuate) { get; set; } | シンプルリンクの actuate 属性を取得または設定します。 |
| [Arcrole](../../aspose.finance.xbrl/simplelink/arcrole) { get; set; } | シンプルリンクの arcrole を取得または設定します。 |
| [ArcroleTypes](../../aspose.finance.xbrl/schemaref/arcroletypes) { get; set; } | スキーマ内の [`ArcroleType`](../arcroletype) オブジェクトのコレクションを取得します。 |
| [ChildSchemas](../../aspose.finance.xbrl/schemaref/childschemas) { get; } | 子スキーマを取得します。 |
| [Concepts](../../aspose.finance.xbrl/schemaref/concepts) { get; } | スキーマで定義された [`Concept`](../concept) のコレクションを取得します。 |
| [Href](../../aspose.finance.xbrl/simplelink/href) { get; set; } | シンプルリンクの href URI を取得または設定します。 |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/schemaref/linkbaserefcollection) { get; } | スキーマ内の [`LinkbaseRefCollection`](./linkbaserefcollection) を取得します。 |
| [NamespacePrefix](../../aspose.finance.xbrl/schemaref/namespaceprefix) { get; set; } | XBRL インスタンス内のスキーマの名前空間プレフィックスを取得または設定します。 |
| [NamespaceUri](../../aspose.finance.xbrl/schemaref/namespaceuri) { get; set; } | XBRL インスタンス内のスキーマの名前空間 URI を取得または設定します。 |
| [Role](../../aspose.finance.xbrl/simplelink/role) { get; set; } | シンプルリンクの role を取得または設定します。 |
| [RoleTypes](../../aspose.finance.xbrl/schemaref/roletypes) { get; set; } | スキーマ内の [`RoleType`](../roletype) オブジェクトのコレクションを取得します。 |
| [Show](../../aspose.finance.xbrl/simplelink/show) { get; set; } | シンプルリンクの show 属性を取得または設定します。 |
| [TargetNamespace](../../aspose.finance.xbrl/schemaref/targetnamespace) { get; set; } | スキーマのターゲット名前空間を取得または設定します。 |
| [Title](../../aspose.finance.xbrl/simplelink/title) { get; set; } | シンプルリンクの title を取得または設定します。 |
| [Type](../../aspose.finance.xbrl/xlink/type) { get; } | リンクタイプを取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/schemaref/getarcroletypebyuri)(string) | 指定された URI を持つ ArcroleType を取得します。 |
| [GetConceptById](../../aspose.finance.xbrl/schemaref/getconceptbyid)(string) | 指定された ID を持つ概念を取得します。 |
| [GetConceptByLoc](../../aspose.finance.xbrl/schemaref/getconceptbyloc)(Loc) | ロケーターで概念を取得します。 |
| [GetConceptByName](../../aspose.finance.xbrl/schemaref/getconceptbyname)(string) | 指定された名前を持つ概念を取得します。 |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/schemaref/getroletypebyuri)(string) | 指定された URI を持つ RoleType を取得します。 |

### 参照

* class [SimpleLink](../simplelink)
* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
