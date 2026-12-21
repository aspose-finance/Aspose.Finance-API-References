---
title: "RecurringPaymentSyncResponse"
second_title: "Aspose.Finance for .NET API 참조"
description: "정기 결제 동기화 응답 클래스."
type: docs
weight: 1350
url: /ko/net/aspose.finance.ofx.billpay/recurringpaymentsyncresponse/
---
## RecurringPaymentSyncResponse class

정기 결제 동기화 응답 클래스.

```csharp
public class RecurringPaymentSyncResponse : AbstractSyncResponse
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [RecurringPaymentSyncResponse](recurringpaymentsyncresponse)() | 새 인스턴스를 초기화합니다 [`RecurringPaymentSyncResponse`](../recurringpaymentsyncresponse) 클래스. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [BankAccountFrom](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/bankaccountfrom) { get; set; } | `[`BankAccount`](../../aspose.finance.ofx/bankaccount)`의 from을 가져오거나 설정합니다. |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | 동기화 요청의 토큰이 서버 기록 테이블의 가장 오래된 항목보다 오래된 경우 예입니다. 이 경우 일부 응답이 손실되었습니다. 동기화 요청의 토큰이 서버 기록 테이블의 토큰보다 최신이거나 일치하는 경우 아니오입니다. |
| [OfxExtension](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/ofxextension) { get; set; } | [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype)을 가져오거나 설정합니다. |
| [RecurringPaymentTransactionResponses](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/recurringpaymenttransactionresponses) { get; set; } | [`RecurringPaymentTransactionResponse`](../recurringpaymenttransactionresponse) 컬렉션을 가져오거나 설정합니다. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | 새 동기화 토큰을 가져오거나 설정합니다. |

### 또 보기

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- 수정 금지: Aspose.Finance.dll용 xmldocmd에 의해 생성됨 -->
