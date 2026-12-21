---
title: "MailSyncResponse"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "メール同期 レスポンス クラスです。"
type: docs
weight: 2190
url: /ja/net/aspose.finance.ofx.email/mailsyncresponse/
---
## MailSyncResponse class

メール同期 レスポンス クラスです。

```csharp
public class MailSyncResponse : AbstractSyncResponse
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [MailSyncResponse](mailsyncresponse)() | 新しいインスタンスを初期化します [`MailSyncResponse`](../mailsyncresponse) クラス。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | 同期リクエストのトークンがサーバーの履歴テーブルの最も古いエントリより古い場合は Yes。この場合、いくつかのレスポンスが失われています。同期リクエストのトークンがサーバーの履歴テーブルのトークンと同じか新しい場合は No。 |
| [MailTransactionResponses](../../aspose.finance.ofx.email/mailsyncresponse/mailtransactionresponses) { get; set; } | [`MailTransactionResponse`](../mailtransactionresponse) のコレクションを取得または設定します。 |
| [OfxExtension](../../aspose.finance.ofx.email/mailsyncresponse/ofxextension) { get; set; } | [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype) を取得または設定します。 |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | 新しい同期トークンを取得または設定します。 |

### 参照

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Email](../../aspose.finance.ofx.email)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
