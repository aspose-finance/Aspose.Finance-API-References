---
title: "LoanMailSyncResponse"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "ローンメール同期レスポンスクラス。"
type: docs
weight: 3890
url: /ja/net/aspose.finance.ofx.loan/loanmailsyncresponse/
---
## LoanMailSyncResponse class

ローンメール同期レスポンスクラス。

```csharp
public class LoanMailSyncResponse : AbstractSyncResponse
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [LoanMailSyncResponse](loanmailsyncresponse)() | 新しいインスタンスの[`LoanMailSyncResponse`](../loanmailsyncresponse)クラスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [LoanAccountFrom](../../aspose.finance.ofx.loan/loanmailsyncresponse/loanaccountfrom) { get; set; } | [`LoanAccount`](../../aspose.finance.ofx/loanaccount) の送信元を取得または設定します。 |
| [LoanMailTransactionResponses](../../aspose.finance.ofx.loan/loanmailsyncresponse/loanmailtransactionresponses) { get; set; } | [`LoanMailTransactionResponse`](../loanmailtransactionresponse) のコレクションを取得または設定します。 |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | 同期リクエストのトークンがサーバーの履歴テーブルの最も古いエントリより古い場合は Yes。この場合、いくつかのレスポンスが失われています。同期リクエストのトークンがサーバーの履歴テーブルのトークンと同じか新しい場合は No。 |
| [OfxExtension](../../aspose.finance.ofx.loan/loanmailsyncresponse/ofxextension) { get; set; } | [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) を取得または設定します。 |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | 新しい同期トークンを取得または設定します。 |

### 参照

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Loan](../../aspose.finance.ofx.loan)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
