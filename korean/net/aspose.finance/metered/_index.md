---
title: "계량"
second_title: "Aspose.Finance for .NET API 참조"
description: "계량 키를 설정하는 메서드를 제공합니다."
type: docs
weight: 20
url: /ko/net/aspose.finance/metered/
---
## Metered class

계량 키를 설정하는 메서드를 제공합니다.

```csharp
public class Metered
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [Metered](metered)() | 이 클래스의 새 인스턴스를 초기화합니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [SetMeteredKey](../../aspose.finance/metered/setmeteredkey)(string, string) | 계량된 공개 키와 개인 키를 설정합니다. |
| static [GetConsumptionCredit](../../aspose.finance/metered/getconsumptioncredit)() | 소비 크레딧을 가져옵니다. |
| static [GetConsumptionQuantity](../../aspose.finance/metered/getconsumptionquantity)() | 소비 파일 크기를 가져옵니다. |

### 예제

이 예제에서는 계량된 공개 키와 개인 키를 설정하려고 시도합니다.

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

구성 요소 jar 파일:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### 또 보기

* namespace [Aspose.Finance](../../aspose.finance)
* assembly [Aspose.Finance](../../)

<!-- 수정 금지: Aspose.Finance.dll용 xmldocmd에 의해 생성됨 -->
