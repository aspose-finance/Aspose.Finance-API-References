---
title: "BillPayMessageSetV1"
second_title: "Aspose.Finance for .NET API 참조"
description: "청구서 결제 메시지 세트 버전 1입니다."
type: docs
weight: 4420
url: /ko/net/aspose.finance.ofx.profile/billpaymessagesetv1/
---
## BillPayMessageSetV1 class

청구서 결제 메시지 세트 버전 1입니다.

```csharp
public class BillPayMessageSetV1 : AbstractMessageSetVersion
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [BillPayMessageSetV1](billpaymessagesetv1)() | 새 [`BillPayMessageSetV1`](../billpaymessagesetv1) 클래스 인스턴스를 초기화합니다. |

## 속성

| 이름 | 설명 |
| --- | --- |
| [BillPresentmentContext](../../aspose.finance.ofx.profile/billpaymessagesetv1/billpresentmentcontext) { get; set; } | 결제 제공자가 결제 작업에서 청구서 제시 컨텍스트 정보를 지원하는지 여부를 가져오거나 설정합니다. |
| [CanAddPayee](../../aspose.finance.ofx.profile/billpaymessagesetv1/canaddpayee) { get; set; } | 사용자가 수취인을 추가할 수 있는지 여부를 가져오거나 설정합니다. false인 경우, 사용자는 결제 시스템에 의해 사용자의 수취인 목록에 추가된 수취인으로 제한됩니다. |
| [CanModificationModels](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationmodels) { get; set; } | 모델 수정 허용 여부를 가져오거나 설정합니다. |
| [CanModificationPayments](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationpayments) { get; set; } | 결제 수정 허용 여부를 가져오거나 설정합니다. |
| [DaysWithdrawal](../../aspose.finance.ofx.profile/billpaymessagesetv1/dayswithdrawal) { get; set; } | 출금 날짜에 대한 오프셋을 가져오거나 설정합니다. |
| [DefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/defaultdaystopay) { get; set; } | 수표로 결제하는 기본 일수를 가져오거나 설정합니다 (송금 제외). |
| [DifferentFirstPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentfirstpayment) { get; set; } | 모델이 생성한 첫 번째 결제에 대해 다른 금액을 지정하는 지원 여부를 가져오거나 설정합니다. |
| [DifferentLastPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentlastpayment) { get; set; } | 모델이 생성한 마지막 결제에 대해 다른 금액을 지정하는 지원 여부를 가져오거나 설정합니다. |
| [HasExtendedPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/hasextendedpayment) { get; set; } | !:ExtendedPayment 비즈니스 결제를 지원하는지 여부를 가져오거나 설정합니다. |
| [MessageSetCore](../../aspose.finance.ofx.profile/abstractmessagesetversion/messagesetcore) { get; set; } | 가져오거나 설정합니다 [`MessageSetCore`](../abstractmessagesetversion/messagesetcore). |
| [ModelWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/modelwindow) { get; set; } | 모델 창을 가져오거나 설정합니다; 반복 거래가 처리될 예정일 이전에 시스템에 인스턴스화되는 일수를 나타냅니다. |
| [PaymentByAddress](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbyaddress) { get; set; } | 청구 주소로 식별된 수취인(즉, [`Payee`](../../aspose.finance.ofx/payee))에 대한 결제를 지원하는지 여부를 가져오거나 설정합니다. |
| [PaymentByPayeeId](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbypayeeid) { get; set; } | 서버 제공 수취인 ID로 식별된 수취인에 대한 결제를 지원하는지 여부를 가져오거나 설정합니다. |
| [PaymentByTransfer](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbytransfer) { get; set; } | 목적지 계좌로 식별된 수취인에 대한 결제 여부를 가져오거나 설정합니다. |
| [PostProcessWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/postprocesswindow) { get; set; } | 거래가 처리된 후 상태 조회가 가능한 일수를 가져오거나 설정합니다. |
| [ProcessingDaysOffs](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingdaysoffs) { get; set; } | 처리가 이루어지지 않는 요일을 가져오거나 설정합니다. |
| [ProcessingEndTime](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingendtime) { get; set; } | 그 날의 처리가 종료되는 시간을 가져오거나 설정합니다. |
| [StatusViaMods](../../aspose.finance.ofx.profile/billpaymessagesetv1/statusviamods) { get; set; } | true인 경우, 서버는 !:PaymentModResponse 메시지를 통해 서버 주도 결제 상태 변경 통신을 지원합니다. |
| [TransferDaysWithdraw](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdayswithdraw) { get; set; } | 송금으로 결제하기 위해 자금이 인출되는 처리일 이전 일수를 가져오거나 설정합니다. |
| [TransferDefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdefaultdaystopay) { get; set; } | 송금으로 결제하는 기본 일수를 가져오거나 설정합니다. |

### 또 보기

* class [AbstractMessageSetVersion](../abstractmessagesetversion)
* namespace [Aspose.Finance.Ofx.Profile](../../aspose.finance.ofx.profile)
* assembly [Aspose.Finance](../../)

<!-- 수정 금지: Aspose.Finance.dll용 xmldocmd에 의해 생성됨 -->
