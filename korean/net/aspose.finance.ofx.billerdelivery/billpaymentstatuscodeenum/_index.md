---
title: "BillPaymentStatusCodeEnum"
second_title: "Aspose.Finance for .NET API 참조"
description: "청구서 결제 상태 코드 열거형."
type: docs
weight: 1440
url: /ko/net/aspose.finance.ofx.billerdelivery/billpaymentstatuscodeenum/
---
## BillPaymentStatusCodeEnum enumeration

청구서 결제 상태 코드 열거형.

```csharp
public enum BillPaymentStatusCodeEnum
```

### 값

| 이름 | 값 | 설명 |
| --- | --- | --- |
| PAIDOUTOFBAND | `0` | 이 청구서에 대해 OFX를 통해 상태를 보고하지 않는 메커니즘으로 결제가 시작되었습니다. 이 상태는 고객이 현금이나 수표로 청구서 발행자에게 직접 지불했거나 OFX를 통해 결제 상태를 보고하지 않는 메커니즘으로 전자 결제를 시작했음을 나타내기 위한 것입니다. |
| AUTOPAY | `1` | 청구서 발행자 또는 서비스 제공자는 고객의 사전 승인을 기반으로 결제를 시작합니다. 일반적으로 종료 날짜가 정의되지 않은 “취소될 때까지 유효” 지시입니다. 미국에서는 이는 종종 반복적인 사전 승인 ACH 직불을 사용하여 구현되며, 일부 청구서 발행자는 신용카드를 통한 사전 승인 자동 결제를 제공하기도 합니다. 예시로는 주택 담보 대출 상환을 위한 월별 공제, 체크 계좌에서 신용카드로의 정기 결제, 그리고 많은 유틸리티에서 제공하는 자동 결제 서비스(APS)가 있습니다. NONE과 마찬가지로, 이는 청구서의 초기 결제 상태일 수 있습니다. |
| CANCELLED | `2` | 고객이 이전에 예약된 결제를 취소했습니다. |
| UNPAYABLE | `3` | 이 청구서에 허용된 결제 수단 중 어느 것도 결제 제공자가 지원하지 않습니다. 이는 청구서가 청구서 디렉터리 항목에 허용된 결제 수단의 하위 집합으로 결제를 제한하는 경우에 사용됩니다. 결제 제공자 또는 청구서 발행자가 등록 및 계정 활성화 후 지원하는 결제 수단 유형을 변경한 경우 발생할 수 있습니다. |
| NONE | `4` | 이 청구서에 대해 예약된 결제가 없으며, 결제도 이루어지지 않았습니다. 이는 청구서의 초기 결제 상태일 수 있습니다. |
| SCHEDULED | `5` | 결제가 예약되었지만 아직 이 청구서에 대해 처리되지 않았습니다. |
| PROCESSED | `6` | 결제가 이 청구서에 대해 처리되었으며, 더 이상 취소할 수 없습니다. |
| POSTED | `7` | 청구서 발행자가 이 청구서에 대한 결제를 게시했습니다. |

### 또 보기

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- 수정 금지: Aspose.Finance.dll용 xmldocmd에 의해 생성됨 -->
