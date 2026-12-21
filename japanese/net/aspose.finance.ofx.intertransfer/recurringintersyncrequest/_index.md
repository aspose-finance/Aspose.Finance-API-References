---
title: "RecurringInterSyncRequest"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "定期インターバンク取引同期リクエストクラス。"
type: docs
weight: 2560
url: /ja/net/aspose.finance.ofx.intertransfer/recurringintersyncrequest/
---
## RecurringInterSyncRequest class

定期インターバンク取引同期リクエストクラス。

```csharp
public class RecurringInterSyncRequest : AbstractSyncRequest
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [RecurringInterSyncRequest](recurringintersyncrequest)() | 新しいインスタンスを初期化します [`RecurringInterSyncRequest`](../recurringintersyncrequest) クラス。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.intertransfer/recurringintersyncrequest/accountfrom) { get; set; } | 取得または設定します [`BankAccount`](../../aspose.finance.ofx/bankaccount) または [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) または [`LoanAccount`](../../aspose.finance.ofx/loanaccount) の送信元。 |
| [OfxExtension](../../aspose.finance.ofx.intertransfer/recurringintersyncrequest/ofxextension) { get; set; } | [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) を取得または設定します。 |
| [RecurringInterTransactionRequests](../../aspose.finance.ofx.intertransfer/recurringintersyncrequest/recurringintertransactionrequests) { get; set; } | 取得または設定します [`RecurringInterTransactionRequest`](../recurringintertransactionrequest) のコレクション。 |
| [Refresh](../../aspose.finance.ofx/abstractsyncrequest/refresh) { get; set; } | 現在の状態のリフレッシュ要求かどうかを取得または設定します。 |
| [RejectIfMisssing](../../aspose.finance.ofx/abstractsyncrequest/rejectifmisssing) { get; set; } | はいの場合、クライアントトークンが期限切れの場合はリクエストを処理しません。 |
| [Token](../../aspose.finance.ofx/abstractsyncrequest/token) { get; set; } | トークンを取得または設定します。 |
| [TokenOnly](../../aspose.finance.ofx/abstractsyncrequest/tokenonly) { get; set; } | 履歴なしで現在のトークンのみを要求するかどうかを取得または設定します。 |

### 参照

* class [AbstractSyncRequest](../../aspose.finance.ofx/abstractsyncrequest)
* namespace [Aspose.Finance.Ofx.InterTransfer](../../aspose.finance.ofx.intertransfer)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
