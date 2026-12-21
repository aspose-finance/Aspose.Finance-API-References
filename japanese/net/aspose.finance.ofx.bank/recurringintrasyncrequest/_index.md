---
title: "RecurringIntraSyncRequest"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "定期的な銀行間取引同期リクエストクラス。"
type: docs
weight: 590
url: /ja/net/aspose.finance.ofx.bank/recurringintrasyncrequest/
---
## RecurringIntraSyncRequest class

定期的な銀行間取引同期リクエストクラス。

```csharp
public class RecurringIntraSyncRequest : AbstractSyncRequest
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [RecurringIntraSyncRequest](recurringintrasyncrequest)() | 新しいインスタンスの [`RecurringIntraSyncRequest`](../recurringintrasyncrequest) クラスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/recurringintrasyncrequest/accountfrom) { get; set; } | 取得または設定します [`BankAccount`](../../aspose.finance.ofx/bankaccount) または [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) または [`LoanAccount`](../../aspose.finance.ofx/loanaccount) の送信元。 |
| [OfxExtension](../../aspose.finance.ofx.bank/recurringintrasyncrequest/ofxextension) { get; set; } | [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) を取得または設定します。 |
| [RecurringIntraTransactionRequests](../../aspose.finance.ofx.bank/recurringintrasyncrequest/recurringintratransactionrequests) { get; set; } | 取得または設定する [`RecurringIntraTransactionRequest`](../recurringintratransactionrequest) のコレクションです。 |
| [Refresh](../../aspose.finance.ofx/abstractsyncrequest/refresh) { get; set; } | 現在の状態のリフレッシュ要求かどうかを取得または設定します。 |
| [RejectIfMisssing](../../aspose.finance.ofx/abstractsyncrequest/rejectifmisssing) { get; set; } | はいの場合、クライアントトークンが期限切れの場合はリクエストを処理しません。 |
| [Token](../../aspose.finance.ofx/abstractsyncrequest/token) { get; set; } | トークンを取得または設定します。 |
| [TokenOnly](../../aspose.finance.ofx/abstractsyncrequest/tokenonly) { get; set; } | 履歴なしで現在のトークンのみを要求するかどうかを取得または設定します。 |

### 参照

* class [AbstractSyncRequest](../../aspose.finance.ofx/abstractsyncrequest)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
