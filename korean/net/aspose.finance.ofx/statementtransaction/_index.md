---
title: "StatementTransaction"
second_title: "Aspose.Finance for .NET API 참조"
description: "이 클래스는 단일 거래를 설명합니다. 거래 유형과 게시된 날짜를 식별합니다. 이 클래스는 고객이 거래를 인식할 수 있도록 체크 번호, 수취인 이름 및 메모와 같은 추가 정보를 제공할 수도 있습니다. 거래에는 고객이 거래를 분류하는 데 사용할 수 있는 표준 산업 코드가 있을 수 있습니다."
type: docs
weight: 5730
url: /ko/net/aspose.finance.ofx/statementtransaction/
---
## StatementTransaction class

이 클래스는 단일 거래를 설명합니다. 거래 유형과 게시된 날짜를 식별합니다. 또한 이 클래스는 고객이 거래를 인식할 수 있도록 체크 번호, 수취인 이름 및 메모와 같은 추가 정보를 제공할 수 있습니다. 거래에는 클라이언트가 거래를 분류하는 데 사용할 수 있는 표준 산업 코드가 포함될 수 있습니다.

```csharp
public class StatementTransaction
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [StatementTransaction](statementtransaction)() | 새 인스턴스를 초기화합니다 [`StatementTransaction`](../statementtransaction) 클래스. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [AccountTo](../../aspose.finance.ofx/statementtransaction/accountto) { get; set; } | 대상 계좌를 가져오거나 설정합니다, [`BankAccount`](../bankaccount) 또는 [`CreditCardAccount`](../creditcardaccount). |
| [AvailableDate](../../aspose.finance.ofx/statementtransaction/availabledate) { get; set; } | 자금이 사용 가능한 날짜(가치일)를 가져오거나 설정합니다. |
| [CheckNumber](../../aspose.finance.ofx/statementtransaction/checknumber) { get; set; } | 체크 번호를 가져오거나 설정합니다. |
| [CorrectFinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/correctfinancialinstitutiontransactionid) { get; set; } | 수정된 거래 ID를 가져오거나 설정합니다. 존재하는 경우, 이전에 전송된 거래의 FinancialInstitutionTransactionId이며 이 레코드에 의해 수정됩니다. |
| [CorrectiveAction](../../aspose.finance.ofx/statementtransaction/correctiveaction) { get; set; } | 수정 작업을 가져오거나 설정합니다. |
| [Currency](../../aspose.finance.ofx/statementtransaction/currency) { get; set; } | [`Currency`](./currency)을(를) 가져오거나 설정합니다. |
| [ExtendedName](../../aspose.finance.ofx/statementtransaction/extendedname) { get; set; } | 수취인 또는 거래 설명의 확장 이름을 가져오거나 설정합니다. |
| [FinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/financialinstitutiontransactionid) { get; set; } | 금융 기관에서 발행한 거래 ID를 가져오거나 설정합니다. |
| [ImageDatas](../../aspose.finance.ofx/statementtransaction/imagedatas) { get; set; } | [`ImageData`](../imagedata) 컬렉션을 가져오거나 설정합니다. |
| [Investment401kSource](../../aspose.finance.ofx/statementtransaction/investment401ksource) { get; set; } | 이 거래에 대한 현금 출처를 가져오거나 설정합니다. |
| [Memo](../../aspose.finance.ofx/statementtransaction/memo) { get; set; } | 추가 정보를 가져오거나 설정합니다. |
| [Name](../../aspose.finance.ofx/statementtransaction/name) { get; set; } | 수취인 이름 또는 거래 설명을 가져오거나 설정합니다. |
| [OriginCurrency](../../aspose.finance.ofx/statementtransaction/origincurrency) { get; set; } | 원본 [`Currency`](./currency)을 가져오거나 설정합니다. |
| [Payee](../../aspose.finance.ofx/statementtransaction/payee) { get; set; } | [`Payee`](./payee)를 가져오거나 설정합니다. |
| [PayeeId](../../aspose.finance.ofx/statementtransaction/payeeid) { get; set; } | 가능한 경우 수취인 식별자를 가져오거나 설정합니다. |
| [PostedDate](../../aspose.finance.ofx/statementtransaction/posteddate) { get; set; } | 거래가 계정에 게시된 날짜를 가져오거나 설정합니다. |
| [ReferenceNumber](../../aspose.finance.ofx/statementtransaction/referencenumber) { get; set; } | 거래를 고유하게 식별하는 참조 번호를 가져오거나 설정합니다. |
| [ServerTransactionId](../../aspose.finance.ofx/statementtransaction/servertransactionid) { get; set; } | 서버에서 할당한 거래 ID를 가져오거나 설정합니다. |
| [StandardIndustrialCode](../../aspose.finance.ofx/statementtransaction/standardindustrialcode) { get; set; } | 표준 산업 코드를 가져오거나 설정합니다. |
| [TransactionAmount](../../aspose.finance.ofx/statementtransaction/transactionamount) { get; set; } | 거래 금액을 가져오거나 설정합니다. |
| [TransactionType](../../aspose.finance.ofx/statementtransaction/transactiontype) { get; set; } | 거래 유형을 가져오거나 설정합니다. |
| [UserDate](../../aspose.finance.ofx/statementtransaction/userdate) { get; set; } | 사용자가 거래를 시작한 날짜를(알려진 경우) 가져오거나 설정합니다. |

### 또 보기

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- 수정 금지: Aspose.Finance.dll용 xmldocmd에 의해 생성됨 -->
