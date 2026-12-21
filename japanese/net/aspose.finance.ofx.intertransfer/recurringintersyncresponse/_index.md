---
title: "RecurringInterSyncResponse"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "定期インターバンク取引同期レスポンスクラス。"
type: docs
weight: 2570
url: /ja/net/aspose.finance.ofx.intertransfer/recurringintersyncresponse/
---
## RecurringInterSyncResponse class

定期インターバンク取引同期レスポンスクラス。

```csharp
public class RecurringInterSyncResponse : AbstractSyncResponse
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [RecurringInterSyncResponse](recurringintersyncresponse)() | 新しいインスタンスとして[`RecurringInterSyncResponse`](../recurringintersyncresponse)クラスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.intertransfer/recurringintersyncresponse/accountfrom) { get; set; } | 取得または設定します [`BankAccount`](../../aspose.finance.ofx/bankaccount) または [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) または [`LoanAccount`](../../aspose.finance.ofx/loanaccount) の送信元。 |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | 同期リクエストのトークンがサーバーの履歴テーブルの最も古いエントリより古い場合は Yes。この場合、いくつかのレスポンスが失われています。同期リクエストのトークンがサーバーの履歴テーブルのトークンと同じか新しい場合は No。 |
| [OfxExtension](../../aspose.finance.ofx.intertransfer/recurringintersyncresponse/ofxextension) { get; set; } | [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) を取得または設定します。 |
| [RecurringInterTransactionResponses](../../aspose.finance.ofx.intertransfer/recurringintersyncresponse/recurringintertransactionresponses) { get; set; } | [`RecurringInterTransactionResponse`](../recurringintertransactionresponse) のコレクションを取得または設定します。 |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | 新しい同期トークンを取得または設定します。 |

### 参照

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.InterTransfer](../../aspose.finance.ofx.intertransfer)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
