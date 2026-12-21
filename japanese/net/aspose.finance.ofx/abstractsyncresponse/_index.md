---
title: "AbstractSyncResponse"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "同期レスポンス関連クラスの抽象基底クラス"
type: docs
weight: 110
url: /ja/net/aspose.finance.ofx/abstractsyncresponse/
---
## AbstractSyncResponse class

同期レスポンス関連クラスの抽象基底クラス

```csharp
public class AbstractSyncResponse : AbstractResponse
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | 同期リクエストのトークンがサーバーの履歴テーブルの最も古いエントリより古い場合は Yes。この場合、いくつかのレスポンスが失われています。同期リクエストのトークンがサーバーの履歴テーブルのトークンと同じか新しい場合は No。 |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | 新しい同期トークンを取得または設定します。 |

### 参照

* class [AbstractResponse](../abstractresponse)
* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
