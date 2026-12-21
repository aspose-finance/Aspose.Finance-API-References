---
title: "BillPaymentStatusCodeEnum"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "請求書支払ステータスコード列挙型。"
type: docs
weight: 1440
url: /ja/net/aspose.finance.ofx.billerdelivery/billpaymentstatuscodeenum/
---
## BillPaymentStatusCodeEnum enumeration

請求書支払ステータスコード列挙型。

```csharp
public enum BillPaymentStatusCodeEnum
```

### 値

| 名前 | 値 | 説明 |
| --- | --- | --- |
| PAIDOUTOFBAND | `0` | この請求書に対して、OFX でステータスを報告しない手段で支払いが開始されました。このステータスは、顧客が現金または小切手で請求先に直接支払った、または OFX で支払いステータスを報告しない手段で電子支払いを開始したことを示すことを意図しています。 |
| AUTOPAY | `1` | 請求者またはサービスプロバイダーは、顧客による事前承認（通常は終了日が定められていない「キャンセルされるまで有効」指示）に基づいて支払いを開始します。米国では、これが繰り返しの事前承認済み ACH デビットとして実装されることが多いですが、請求者の中にはクレジットカードによる事前承認自動支払いを提供するところもあります。例としては、住宅ローンの月額控除、当座預金口座からクレジットカードへの定期支払い、そして多くの公共事業者が提供する自動支払いサービス（APS）などがあります。NONE と同様に、これが請求書の初期支払いステータスになることがあります。 |
| CANCELLED | `2` | 顧客は以前にスケジュールされていた支払いをキャンセルしました。 |
| UNPAYABLE | `3` | この請求書で許可されている支払い手段のうち、支払いプロバイダーがサポートしているものはありません。これは、請求書が請求者ディレクトリエントリで許可された支払い手段のサブセットに支払いを制限している場合に使用されます。支払いプロバイダーまたは請求者が登録後やアカウント有効化後にサポートする支払い手段の種類を変更した場合に発生する可能性があります。 |
| NONE | `4` | この請求書には支払いがスケジュールされておらず、支払いも行われていません。これは請求書の初期支払いステータスである可能性があります。 |
| SCHEDULED | `5` | 支払いがスケジュールされていますが、まだこの請求書に対して処理されていません。 |
| PROCESSED | `6` | 支払いはこの請求書に対して処理され、もはやキャンセルできません。 |
| POSTED | `7` | 請求者はこの請求書に対して支払いを記録しました。 |

### 参照

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
