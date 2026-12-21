---
title: "振替"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "投資の移転クラス。"
type: docs
weight: 3580
url: /ja/net/aspose.finance.ofx.investment/transfer/
---
## Transfer class

投資の移転クラス。

```csharp
public class Transfer : AbstractInvestmentTransaction
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [Transfer](transfer)() | [`Transfer`](../transfer) クラスの新しいインスタンスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AverageCostBasis](../../aspose.finance.ofx.investment/transfer/averagecostbasis) { get; set; } | このポジションの平均原価ベースを取得または設定します。 |
| [Investment401kSource](../../aspose.finance.ofx.investment/transfer/investment401ksource) { get; set; } | このポジションのこの証券に対する資金源を取得または設定します。 |
| [InvestmentAccountFrom](../../aspose.finance.ofx.investment/transfer/investmentaccountfrom) { get; set; } | [`InvestmentAccount`](../../aspose.finance.ofx/investmentaccount) の送信元を取得または設定します。 |
| [InvestmentTransaction](../../aspose.finance.ofx.investment/abstractinvestmenttransaction/investmenttransaction) { get; set; } | [`InvestmentTransaction`](../abstractinvestmenttransaction/investmenttransaction) を取得または設定します。 |
| [PositionType](../../aspose.finance.ofx.investment/transfer/positiontype) { get; set; } | ポジションタイプを取得または設定します。 |
| [PurchaseDate](../../aspose.finance.ofx.investment/transfer/purchasedate) { get; set; } | 証券の元の購入日を取得または設定します。 |
| [SecurityId](../../aspose.finance.ofx.investment/transfer/securityid) { get; set; } | [`SecurityId`](./securityid) を取得または設定します。 |
| [SubAccountSecurity](../../aspose.finance.ofx.investment/transfer/subaccountsecurity) { get; set; } | 証券のサブアカウントタイプを取得または設定します。 |
| [TransferAction](../../aspose.finance.ofx.investment/transfer/transferaction) { get; set; } | 転送のアクションを取得または設定します。 |
| [UnitPrice](../../aspose.finance.ofx.investment/transfer/unitprice) { get; set; } | 一般的に引用される単位あたりの価格を取得または設定します。マークアップ/マークダウンは含まれません。株式、投資信託等の株価です。債券の額面パーセンテージです。オプションの場合は1株あたり（契約ではなく）です。 |
| [Units](../../aspose.finance.ofx.investment/transfer/units) { get; set; } | 単位数を取得または設定します。株式分割以外の証券ベースの操作用です。株式、投資信託等の株式数です。債券の額面です。オプションの場合は契約数です。 |

### 参照

* class [AbstractInvestmentTransaction](../abstractinvestmenttransaction)
* namespace [Aspose.Finance.Ofx.Investment](../../aspose.finance.ofx.investment)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
