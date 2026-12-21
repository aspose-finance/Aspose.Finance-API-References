---
title: "AccountSyncResponse"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "サービス有効化同期レスポンスクラスです。"
type: docs
weight: 5540
url: /ja/net/aspose.finance.ofx.signup/accountsyncresponse/
---
## AccountSyncResponse class

サービス有効化同期レスポンスクラスです。

```csharp
public class AccountSyncResponse : AbstractSyncResponse
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [AccountSyncResponse](accountsyncresponse)() | 新しい [`AccountSyncResponse`](../accountsyncresponse) クラスのインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AccountTransactionResponses](../../aspose.finance.ofx.signup/accountsyncresponse/accounttransactionresponses) { get; set; } | [`AccountTransactionResponse`](../accounttransactionresponse) のコレクションを取得または設定します。 |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | 同期リクエストのトークンがサーバーの履歴テーブルの最も古いエントリより古い場合は Yes。この場合、いくつかのレスポンスが失われています。同期リクエストのトークンがサーバーの履歴テーブルのトークンと同じか新しい場合は No。 |
| [OfxExtension](../../aspose.finance.ofx.signup/accountsyncresponse/ofxextension) { get; set; } | [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) を取得または設定します。 |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | 新しい同期トークンを取得または設定します。 |

### 参照

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Signup](../../aspose.finance.ofx.signup)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
