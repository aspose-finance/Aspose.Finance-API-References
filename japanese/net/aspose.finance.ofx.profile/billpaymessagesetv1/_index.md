---
title: "BillPayMessageSetV1"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "請求支払いメッセージセット バージョン1です。"
type: docs
weight: 4420
url: /ja/net/aspose.finance.ofx.profile/billpaymessagesetv1/
---
## BillPayMessageSetV1 class

請求支払いメッセージセット バージョン1です。

```csharp
public class BillPayMessageSetV1 : AbstractMessageSetVersion
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [BillPayMessageSetV1](billpaymessagesetv1)() | [`BillPayMessageSetV1`](../billpaymessagesetv1) クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [BillPresentmentContext](../../aspose.finance.ofx.profile/billpaymessagesetv1/billpresentmentcontext) { get; set; } | 支払いプロバイダーが支払い操作で請求書提示コンテキスト情報をサポートするかどうかを取得または設定します。 |
| [CanAddPayee](../../aspose.finance.ofx.profile/billpaymessagesetv1/canaddpayee) { get; set; } | ユーザーが受取人を追加できるかどうかを取得または設定します。false の場合、ユーザーは支払いシステムによってユーザーの受取人リストに追加された受取人に制限されます。 |
| [CanModificationModels](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationmodels) { get; set; } | モデルへの変更を許可するかどうかを取得または設定します。 |
| [CanModificationPayments](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationpayments) { get; set; } | 支払いへの変更を許可するかどうかを取得または設定します。 |
| [DaysWithdrawal](../../aspose.finance.ofx.profile/billpaymessagesetv1/dayswithdrawal) { get; set; } | 引き出し日付へのオフセットを取得または設定します。 |
| [DefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/defaultdaystopay) { get; set; } | 小切手で支払うデフォルトの日数（振替を除く）を取得または設定します。 |
| [DifferentFirstPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentfirstpayment) { get; set; } | モデルが生成する最初の支払いに対して異なる金額を指定するサポートの有無を取得または設定します |
| [DifferentLastPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentlastpayment) { get; set; } | モデルが生成する最後の支払いに対して異なる金額を指定するサポートの有無を取得または設定します |
| [HasExtendedPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/hasextendedpayment) { get; set; } | !:ExtendedPayment ビジネス支払いのサポートの有無を取得または設定します。 |
| [MessageSetCore](../../aspose.finance.ofx.profile/abstractmessagesetversion/messagesetcore) { get; set; } | 取得または設定します [`MessageSetCore`](../abstractmessagesetversion/messagesetcore) を。 |
| [ModelWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/modelwindow) { get; set; } | モデルウィンドウを取得または設定します。定期取引が処理予定になる前にシステム上でインスタンス化されるまでの日数です。 |
| [PaymentByAddress](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbyaddress) { get; set; } | 請求先住所で識別される受取人への支払いをサポートするかどうかを取得または設定します。つまり、[`Payee`](../../aspose.finance.ofx/payee) です。 |
| [PaymentByPayeeId](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbypayeeid) { get; set; } | サーバー提供の受取人IDで識別される受取人への支払いをサポートするかどうかを取得または設定します。 |
| [PaymentByTransfer](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbytransfer) { get; set; } | 宛先口座で識別される受取人への支払いかどうかを取得または設定します。 |
| [PostProcessWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/postprocesswindow) { get; set; } | 取引が処理された後、ステータス照会が可能になるまでの日数を取得または設定します。 |
| [ProcessingDaysOffs](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingdaysoffs) { get; set; } | 処理が行われない曜日を取得または設定します。 |
| [ProcessingEndTime](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingendtime) { get; set; } | その日の処理が終了する時刻を取得または設定します。 |
| [StatusViaMods](../../aspose.finance.ofx.profile/billpaymessagesetv1/statusviamods) { get; set; } | true の場合、サーバーは !:PaymentModResponse メッセージを使用したサーバー起動型支払ステータス変更の通信をサポートします。 |
| [TransferDaysWithdraw](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdayswithdraw) { get; set; } | 振替による支払いのために資金が引き出される処理日以前の日数を取得または設定します。 |
| [TransferDefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdefaultdaystopay) { get; set; } | 振替で支払うデフォルトの日数を取得または設定します。 |

### 参照

* class [AbstractMessageSetVersion](../abstractmessagesetversion)
* namespace [Aspose.Finance.Ofx.Profile](../../aspose.finance.ofx.profile)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
