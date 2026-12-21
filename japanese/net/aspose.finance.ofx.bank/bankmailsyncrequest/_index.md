---
title: "BankMailSyncRequest"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "銀行メール同期リクエストクラス。"
type: docs
weight: 330
url: /ja/net/aspose.finance.ofx.bank/bankmailsyncrequest/
---
## BankMailSyncRequest class

銀行メール同期リクエストクラス。

```csharp
public class BankMailSyncRequest : AbstractSyncRequest
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [BankMailSyncRequest](bankmailsyncrequest)() | [`BankMailSyncRequest`](../bankmailsyncrequest) クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/bankmailsyncrequest/accountfrom) { get; set; } | 取得または設定する対象は、[`BankAccount`](../../aspose.finance.ofx/bankaccount) または [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) です。 |
| [BankMailTransactionRequests](../../aspose.finance.ofx.bank/bankmailsyncrequest/bankmailtransactionrequests) { get; set; } | 取得または設定します: [`BankMailTransactionRequest`](../bankmailtransactionrequest) のコレクション。 |
| [IncludeImages](../../aspose.finance.ofx.bank/bankmailsyncrequest/includeimages) { get; set; } | クライアントがメッセージ本文に画像付きメールを受け入れる場合は True。クライアントがメッセージ本文に画像付きメールを受け入れない場合は False。 |
| [OfxExtension](../../aspose.finance.ofx.bank/bankmailsyncrequest/ofxextension) { get; set; } | [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) を取得または設定します。 |
| [Refresh](../../aspose.finance.ofx/abstractsyncrequest/refresh) { get; set; } | 現在の状態のリフレッシュ要求かどうかを取得または設定します。 |
| [RejectIfMisssing](../../aspose.finance.ofx/abstractsyncrequest/rejectifmisssing) { get; set; } | はいの場合、クライアントトークンが期限切れの場合はリクエストを処理しません。 |
| [Token](../../aspose.finance.ofx/abstractsyncrequest/token) { get; set; } | トークンを取得または設定します。 |
| [TokenOnly](../../aspose.finance.ofx/abstractsyncrequest/tokenonly) { get; set; } | 履歴なしで現在のトークンのみを要求するかどうかを取得または設定します。 |
| [UseHtml](../../aspose.finance.ofx.bank/bankmailsyncrequest/usehtml) { get; set; } | クライアントが HTML 応答を希望する場合は True、プレーンテキストを希望する場合は False。 |

### 参照

* class [AbstractSyncRequest](../../aspose.finance.ofx/abstractsyncrequest)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
