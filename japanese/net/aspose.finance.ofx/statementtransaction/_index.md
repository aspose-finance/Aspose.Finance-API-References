---
title: "StatementTransaction"
second_title: "Aspose.Finance (.NET 用) API リファレンス"
description: "このクラスは単一の取引を表します。取引の種類と取引が記帳された日付を識別します。クラスは、取引の小切手番号、受取人名、メモを顧客が認識できるようにする追加情報も提供できます。取引には、クライアントが取引を分類するために使用できる Standard Industrial Code を持たせることができます。"
type: docs
weight: 5730
url: /ja/net/aspose.finance.ofx/statementtransaction/
---
## StatementTransaction class

このクラスは単一の取引を記述します。取引の種類と掲載日を識別します。クラスは顧客が取引を認識できるように、チェック番号、支払先名、メモといった追加情報も提供できます。取引には、クライアントが取引を分類するために使用できる標準産業コードが付与されることがあります。

```csharp
public class StatementTransaction
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [StatementTransaction](statementtransaction)() | 新しいインスタンスの [`StatementTransaction`](../statementtransaction) クラスを初期化します。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [AccountTo](../../aspose.finance.ofx/statementtransaction/accountto) { get; set; } | [`BankAccount`](../bankaccount) または [`CreditCardAccount`](../creditcardaccount) の宛先口座を取得または設定します。 |
| [AvailableDate](../../aspose.finance.ofx/statementtransaction/availabledate) { get; set; } | 資金が利用可能になる日付（価値日）を取得または設定します。 |
| [CheckNumber](../../aspose.finance.ofx/statementtransaction/checknumber) { get; set; } | 小切手番号を取得または設定します。 |
| [CorrectFinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/correctfinancialinstitutiontransactionid) { get; set; } | 訂正された取引 ID を取得または設定します。存在する場合、このレコードによって訂正される、以前に送信された取引の FinancialInstitutionTransactionId です。 |
| [CorrectiveAction](../../aspose.finance.ofx/statementtransaction/correctiveaction) { get; set; } | 是正アクションを取得または設定します。 |
| [Currency](../../aspose.finance.ofx/statementtransaction/currency) { get; set; } | [`Currency`](./currency) を取得または設定します。 |
| [ExtendedName](../../aspose.finance.ofx/statementtransaction/extendedname) { get; set; } | 受取人の拡張名または取引の説明を取得または設定します。 |
| [FinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/financialinstitutiontransactionid) { get; set; } | 金融機関が発行した取引 ID を取得または設定します。 |
| [ImageDatas](../../aspose.finance.ofx/statementtransaction/imagedatas) { get; set; } | [`ImageData`](../imagedata) のコレクションを取得または設定します。 |
| [Investment401kSource](../../aspose.finance.ofx/statementtransaction/investment401ksource) { get; set; } | この取引の現金源を取得または設定します。 |
| [Memo](../../aspose.finance.ofx/statementtransaction/memo) { get; set; } | 追加情報を取得または設定します。 |
| [Name](../../aspose.finance.ofx/statementtransaction/name) { get; set; } | 受取人の名前または取引の説明を取得または設定します。 |
| [OriginCurrency](../../aspose.finance.ofx/statementtransaction/origincurrency) { get; set; } | 元[`Currency`](./currency) を取得または設定します。 |
| [Payee](../../aspose.finance.ofx/statementtransaction/payee) { get; set; } | [`Payee`](./payee) を取得または設定します。 |
| [PayeeId](../../aspose.finance.ofx/statementtransaction/payeeid) { get; set; } | 利用可能な場合、受取人識別子を取得または設定します。 |
| [PostedDate](../../aspose.finance.ofx/statementtransaction/posteddate) { get; set; } | 取引がアカウントに掲載された日付を取得または設定します。 |
| [ReferenceNumber](../../aspose.finance.ofx/statementtransaction/referencenumber) { get; set; } | 取引を一意に識別する参照番号を取得または設定します。 |
| [ServerTransactionId](../../aspose.finance.ofx/statementtransaction/servertransactionid) { get; set; } | サーバーが割り当てた取引 ID を取得または設定します。 |
| [StandardIndustrialCode](../../aspose.finance.ofx/statementtransaction/standardindustrialcode) { get; set; } | Standard Industrial Code を取得または設定します。 |
| [TransactionAmount](../../aspose.finance.ofx/statementtransaction/transactionamount) { get; set; } | 取引金額を取得または設定します。 |
| [TransactionType](../../aspose.finance.ofx/statementtransaction/transactiontype) { get; set; } | 取引タイプを取得または設定します。 |
| [UserDate](../../aspose.finance.ofx/statementtransaction/userdate) { get; set; } | ユーザーが取引を開始した日付（既知の場合）を取得または設定します。 |

### 参照

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- 編集しないでください: xmldocmd によって Aspose.Finance.dll 用に生成されました -->
