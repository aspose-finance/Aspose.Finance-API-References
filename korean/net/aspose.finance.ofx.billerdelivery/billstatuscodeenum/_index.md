---
title: "BillStatusCodeEnum"
second_title: "Aspose.Finance for .NET API 참조"
description: "청구서 상태 코드 열거형."
type: docs
weight: 1470
url: /ko/net/aspose.finance.ofx.billerdelivery/billstatuscodeenum/
---
## BillStatusCodeEnum enumeration

청구서 상태 코드 열거형.

```csharp
public enum BillStatusCodeEnum
```

### 값

| 이름 | 값 | 설명 |
| --- | --- | --- |
| WITHDRAWN | `0` | 청구서 발행자 또는 게시자는 더 이상 이 청구서를 표시하고 싶어하지 않습니다. |
| UNDELIVERABLE | `1` | 이 청구서를 소비자에게 적시에 전달하려는 시도가 실패했습니다. 이 상태는 일반적으로 소비자에게 청구서를 제시할 때 사용되지 않습니다. 그러나 이 상태를 사용하는 알림은 많은 유용한 경우를 포괄합니다. |
| NEW | `2` | 서버가 청구서를 클라이언트 또는 클라이언트 프록시에게 전송하지 않았습니다. 이는 청구서의 초기 상태 코드입니다. |
| DELIVERED | `3` | 서버가 청구서를 클라이언트 또는 클라이언트 프록시에게 전송했습니다. |
| VIEWED | `4` | 고객이 청구서를 확인했습니다. 이전 상태가 DELIVERED였음을 의미합니다. |
| RETIRED | `5` | 고객이 더 이상 이 청구서를 보길 원하지 않습니다. 이전 상태가 DELIVERED였음을 의미합니다. |

### 또 보기

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- 수정 금지: Aspose.Finance.dll용 xmldocmd에 의해 생성됨 -->
