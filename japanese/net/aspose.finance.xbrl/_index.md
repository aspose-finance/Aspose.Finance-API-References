---
title: "Aspose.Finance.Xbrl"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: 
type: docs
weight: 210
url: /ja/net/aspose.finance.xbrl/
---


## クラス

| クラス | 説明 |
| --- | --- |
| [Arc](./arc) | Arc タイプを持つ Xlink の基底抽象クラスです。 |
| [ArcroleReference](./arcrolereference) | このクラスは Linkbase または XBRL インスタンスで使用されるカスタム arcrole 値を解決するために使用されます。 |
| [ArcroleType](./arcroletype) | このクラスはカスタム arc role タイプを定義するために使用されます。 |
| [CalculationArc](./calculationarc) | このクラスは Arc タイプを持つ [`Xlink`](../aspose.finance.xbrl/xlink) です。計算目的で Concepts がどのように相互に関連するかを定義します。 |
| [CalculationLink](./calculationlink) | このクラスはタクソノミー内の Concepts 間の計算リレーションシップを記述します。 |
| [CalculationLinkbaseRef](./calculationlinkbaseref) | このクラスはリンクベース参照の計算に使用されます。 |
| [Concept](./concept) | Concepts は 2 つの等価な方法で定義されます。構文的観点では、Concept は XML Schema の要素定義であり、要素が item 要素置換グループまたは tuple 要素置換グループに属することを定義します。意味的レベルでは、Concept はビジネス活動の活動や性質に関して報告できる事実の種類の定義です。 |
| [Context](./context) | このクラスは、項目の値を理解するために適切なコンテキストを提供するエンティティ、期間、シナリオを含みます。 |
| [ContextEntity](./contextentity) | [`Context`](../aspose.finance.xbrl/context) のエンティティです。 |
| [ContextPeriod](./contextperiod) | [`Context`](../aspose.finance.xbrl/context) の期間です。 |
| [ContextSenario](./contextsenario) | [`Context`](../aspose.finance.xbrl/context) のシナリオです。 |
| [DefinitionArc](./definitionarc) | このクラスは Arc タイプを持つ [`Xlink`](../aspose.finance.xbrl/xlink) です。Concepts 間のさまざまな種類のリレーションシップを定義します。 |
| [DefinitionLink](./definitionlink) | このクラスは、タクソノミー内の概念間のさまざまな雑多な関係を含むことを目的としています。 |
| [DefinitionLinkbaseRef](./definitionlinkbaseref) | このクラスは、リンクベース参照の定義に使用されます。 |
| [DimensionMember](./dimensionmember) | このクラスはディメンションメンバーを表します。定義は https://www.xbrl.org/specification/dimensions/rec-2012-01-25/dimensions-rec-2006-09-18+corrected-errata-2012-01-25-clean.html にあります。 |
| [Fact](./fact) | Fact は単純である場合、その値は単純なコンテンツとして表現する必要があります。また、Fact は複合である場合、その値は他の単純または複合の Fact から構成されます。単純な Fact は [`Item`](../aspose.finance.xbrl/item) を使用して表現されます。複合 Fact は [`Tuple`](../aspose.finance.xbrl/tuple)tuple を使用して表現されます。 |
| [Footnote](./footnote) | このクラスはリソース型の [`Xlink`](../aspose.finance.xbrl/xlink) です。[`FootnoteLink`](../aspose.finance.xbrl/footnotelink) で許可されている唯一のリソースです。 |
| [FootnoteArc](./footnotearc) | このクラスはアーク型の [`Xlink`](../aspose.finance.xbrl/xlink) です。FootnoteLink に含まれています。 |
| [FootnoteLink](./footnotelink) | このクラスは、XBRL インスタンス内の Fact 間の不規則な関係を記述するロケーター、リソース、アークを含みます。 |
| [IOConfig](./ioconfig) |  |
| [Item](./item) | アイテムは XBRL アイテム要素の置換グループ内の要素です。単純 Fact の値と、その Fact を正しく解釈するために必要なコンテキスト（数値アイテムの場合は単位）への参照を含みます。 |
| [Label](./label) | このクラスはリソース型の [`Xlink`](../aspose.finance.xbrl/xlink) です。各タクソノミーはビジネス報告概念の集合を表す要素セットを定義しますが、これらの概念に対する人間が読める XBRL ドキュメント（ラベル（各概念の人間が読める名前として使用される文字列）やその他の説明ドキュメントを含む）は、ラベルリンクベース内のリソース要素に格納されています。 |
| [LabelArc](./labelarc) | このクラスはアーク型の [`Xlink`](../aspose.finance.xbrl/xlink) です。概念を [`Label`](../aspose.finance.xbrl/label) リソースと接続します。 |
| [LabelLink](./labellink) | このクラスは、概念とそれらの概念に対するテキストドキュメントおよびラベルとの関係を含むことを目的としています。 |
| [LabelLinkbaseRef](./labellinkbaseref) | このクラスはラベルリンクベース参照に使用されます。 |
| [LinkbaseRef](./linkbaseref) | このクラスはリンクベース参照に使用されます。 |
| [LinkbaseRefCollection](./linkbaserefcollection) | スキーマリンクベース参照のコレクション。 |
| [LoadOptions](./loadoptions) | さまざまなタイプのファイル読み込みオプションを構成するための基底クラス |
| [Loc](./loc) | このクラスはロケーター型の [`Xlink`](../aspose.finance.xbrl/xlink) です。 |
| [LocalCacheService](./localcacheservice) | このクラスはスキーマおよびリンクベースの外部ファイル用のローカルキャッシュサービスです。 |
| [Locator](./locator) | ロケーター型の Xlink の基本抽象クラスです。 |
| [PresentationArc](./presentationarc) | このクラスはアーク型の [`Xlink`](../aspose.finance.xbrl/xlink) です。概念がプレゼンテーションのためにどのように相互に関連するかを定義します。 |
| [PresentationLink](./presentationlink) | このクラスは、タクソノミー内の概念間のプレゼンテーション関係を記述することを目的としています。 |
| [PresentationLinkbaseRef](./presentationlinkbaseref) | このクラスはプレゼンテーションリンクベース参照に使用されます。 |
| [QualifiedName](./qualifiedname) | XML スキーマ型 \"QName\" は http://www.w3.org/2001/XMLSchema 名前空間で定義されています。 |
| [Reference](./reference) | このクラスはリソース型の [`Xlink`](../aspose.finance.xbrl/xlink) です。公開されたビジネス、金融、会計文献の権威ある記述に概念の定義を根拠付けることを可能にします。 |
| [ReferenceArc](./referencearc) | このクラスはアーク型の [`Xlink`](../aspose.finance.xbrl/xlink) です。概念を参照リソースと接続します。 |
| [ReferenceLink](./referencelink) | このクラスは、概念に意味を与える、公開されたビジネス、金融、会計文献の権威ある記述への参照との関係を含むことを目的としています。 |
| [ReferenceLinkbaseRef](./referencelinkbaseref) | このクラスは参照リンクベース参照に使用されます。 |
| [ReferencePart](./referencepart) | [`Reference`](../aspose.finance.xbrl/reference) の子メンバーです。 |
| [Resource](./resource) | Resource タイプを持つ Xlink の基底抽象クラスです。 |
| [RoleReference](./rolereference) | このクラスは XBRL インスタンスで、脚注リンクで使用されるカスタムロール属性値の定義を参照するために使用されます。 |
| [RoleType](./roletype) | このクラスはカスタムロールタイプを定義するために使用されます。 |
| [SaveOptions](./saveoptions) | 保存オプションを表します。 |
| [SchemaRef](./schemaref) | このクラスは、XBRL インスタンスをサポートする DTS の一部となるタクソノミースキーマへの参照です。 |
| [SchemaRefCollection](./schemarefcollection) | スキーマ参照のコレクションです。 |
| [SecHtmlReportSaveOption](./sechtmlreportsaveoption) | SEC HTML レポートを保存するオプションを表します。 |
| [SimpleLink](./simplelink) | シンプルタイプ Xlink です。 |
| [Tuple](./tuple) | タプルは XBRL タプル要素の置換グループ内の要素です。タプルは複合事実の各部分を結び付けるために使用されます。これらの構成要素自体も事実ですが、互いに照らし合わせて解釈する必要があります。例えば、会社の取締役の名前、年齢、報酬は正しく理解されるために一緒にグループ化する必要があります。 |
| [Unit](./unit) | このクラスは数値項目が測定された単位を指定するために使用されます。 |
| [XbrlDocument](./xbrldocument) | 1 つ以上の XBRL インスタンスを含む XBRL ドキュメントです。 |
| [XbrlException](./xbrlexception) | Aspose.Finance.Xbrl で指定されたエラーが発生したときにスローされる例外です。 |
| [XbrlInstance](./xbrlinstance) | XBRL インスタンスは、ルート要素が xbrl タグを持つ XML フラグメントです。XBRL インスタンスはビジネスレポートの事実を含み、各事実はそれらのサポート DTS で定義された [`Concept`](../aspose.finance.xbrl/concept) に対応しています。XBRL インスタンスはまた、事実を解釈するために必要な追加情報を提供するコンテキストと単位も含みます。 |
| [XbrlInstanceCollection](./xbrlinstancecollection) | XBRL インスタンスのコレクションです。 |
| [Xlink](./xlink) | シンプルリンク、拡張リンクなど、XBRL のあらゆる種類のリンクのための抽象クラスです。 |
## 列挙

| 列挙 | 説明 |
| --- | --- |
| [ArcUse](./arcuse) | アーク使用列挙型です。 |
| [ContextPeriodType](./contextperiodtype) | [`ContextPeriod`](../aspose.finance.xbrl/contextperiod) タイプ列挙型です。 |
| [ElementBalanceType](./elementbalancetype) | [`Concept`](../aspose.finance.xbrl/concept) バランスタイプ列挙型です。 |
| [ElementPeriodType](./elementperiodtype) | [`Concept`](../aspose.finance.xbrl/concept) 期間タイプ列挙型です。 |
| [ElementSubstitutionGroup](./elementsubstitutiongroup) | [`Concept`](../aspose.finance.xbrl/concept) 置換タイプ列挙型です。 |
| [ReferenceRole](./referencerole) | 参照ロール列挙型です。 |
| [SaveFormat](./saveformat) |  |
| [UnitType](./unittype) | 単位タイプ列挙型です。 |
| [XbrlExceptionType](./xbrlexceptiontype) | カスタム例外タイプコードを表します。 |
| [XlinkType](./xlinktype) | Xlink タイプ列挙型です。 |

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
