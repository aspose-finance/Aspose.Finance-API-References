---
title: "IntraSyncResponse"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "銀行内部取引同期レスポンスクラス。"
type: docs
weight: 500
url: /ja/net/aspose.finance.ofx.bank/intrasyncresponse/
---
## IntraSyncResponse class

銀行内部取引同期レスポンスクラス。

```csharp
public class IntraSyncResponse : AbstractSyncResponse
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [IntraSyncResponse](intrasyncresponse)() | [`IntraSyncResponse`](../intrasyncresponse) クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/intrasyncresponse/accountfrom) { get; set; } | 取得または設定します [`BankAccount`](../../aspose.finance.ofx/bankaccount) または [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) または [`LoanAccount`](../../aspose.finance.ofx/loanaccount) の送信元。 |
| [IntraTransactionResponses](../../aspose.finance.ofx.bank/intrasyncresponse/intratransactionresponses) { get; set; } | [`IntraTransactionResponse`](../intratransactionresponse) のコレクションを取得または設定します。 |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | 同期リクエストのトークンがサーバーの履歴テーブルの最も古いエントリより古い場合は Yes。この場合、いくつかのレスポンスが失われています。同期リクエストのトークンがサーバーの履歴テーブルのトークンと同じか新しい場合は No。 |
| [OfxExtension](../../aspose.finance.ofx.bank/intrasyncresponse/ofxextension) { get; set; } | [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) を取得または設定します。 |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | 新しい同期トークンを取得または設定します。 |

### 参照

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
