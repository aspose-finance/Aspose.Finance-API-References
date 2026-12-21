---
title: "StopCheckSyncResponse"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "停止チェック同期レスポンスクラス。"
type: docs
weight: 750
url: /ja/net/aspose.finance.ofx.bank/stopchecksyncresponse/
---
## StopCheckSyncResponse class

停止チェック同期レスポンスクラス。

```csharp
public class StopCheckSyncResponse : AbstractSyncResponse
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [StopCheckSyncResponse](stopchecksyncresponse)() | 新しいインスタンスの [`StopCheckSyncResponse`](../stopchecksyncresponse) クラスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [BankAccountFrom](../../aspose.finance.ofx.bank/stopchecksyncresponse/bankaccountfrom) { get; set; } | 取得または設定します [`BankAccount`](../../aspose.finance.ofx/bankaccount) の送信元。 |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | 同期リクエストのトークンがサーバーの履歴テーブルの最も古いエントリより古い場合は Yes。この場合、いくつかのレスポンスが失われています。同期リクエストのトークンがサーバーの履歴テーブルのトークンと同じか新しい場合は No。 |
| [OfxExtension](../../aspose.finance.ofx.bank/stopchecksyncresponse/ofxextension) { get; set; } | [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) を取得または設定します。 |
| [StopCheckTransactionResponses](../../aspose.finance.ofx.bank/stopchecksyncresponse/stopchecktransactionresponses) { get; set; } | 取得または設定する [`StopCheckTransactionResponse`](../stopchecktransactionresponse) のコレクションです。 |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | 新しい同期トークンを取得または設定します。 |

### 参照

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
