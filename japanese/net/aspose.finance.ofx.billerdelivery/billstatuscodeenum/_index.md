---
title: "BillStatusCodeEnum"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "請求書ステータスコード列挙型。"
type: docs
weight: 1470
url: /ja/net/aspose.finance.ofx.billerdelivery/billstatuscodeenum/
---
## BillStatusCodeEnum enumeration

請求書ステータスコード列挙型。

```csharp
public enum BillStatusCodeEnum
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| WITHDRAWN | `0` | 請求者または発行者はこの請求書を表示したくなくなりました。 |
| UNDELIVERABLE | `1` | この請求書を消費者にタイムリーに配信しようとした試みは失敗しました。このステータスは通常、請求書を消費者に提示する際には使用されません。ただし、このステータスを使用した通知は多くの有用なケースをカバーします。 |
| NEW | `2` | サーバーは請求書をクライアントまたはクライアントプロキシのいずれにも送信していません。これは請求書の初期ステータスコードです。 |
| DELIVERED | `3` | サーバーは請求書をクライアントまたはクライアントプロキシのいずれかに送信しました。 |
| VIEWED | `4` | 顧客は請求書を確認しました。前のステータスは DELIVERED です。 |
| RETIRED | `5` | 顧客はこの請求書をもう見たくありません。前のステータスは DELIVERED です。 |

### 参照

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
