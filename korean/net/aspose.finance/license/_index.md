---
title: "라이선스"
second_title: "Aspose.Finance for .NET API 참조"
description: "구성 요소에 대한 라이선스를 부여하는 메서드를 제공합니다."
type: docs
weight: 10
url: /ko/net/aspose.finance/license/
---
## License class

구성 요소에 대한 라이선스를 부여하는 메서드를 제공합니다.

```csharp
public class License
```

## 생성자

| 이름 | 설명 |
| --- | --- |
| [License](license)() | 이 클래스의 새 인스턴스를 초기화합니다. |

## 메서드

| 이름 | 설명 |
| --- | --- |
| [SetLicense](../../aspose.finance/license/setlicense#setlicense)(Stream) | 구성 요소에 라이선스를 적용합니다. |
| [SetLicense](../../aspose.finance/license/setlicense#setlicense_1)(string) | 구성 요소에 라이선스를 적용합니다. |

### 예제

이 예제에서는 구성 요소가 포함된 폴더, 호출 어셈블리가 포함된 폴더, 엔트리 어셈블리 폴더, 그리고 호출 어셈블리의 임베디드 리소스에서 MyLicense.lic이라는 라이선스 파일을 찾으려고 시도합니다.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

구성 요소 jar 파일:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### 또 보기

* namespace [Aspose.Finance](../../aspose.finance)
* assembly [Aspose.Finance](../../)

<!-- 수정 금지: Aspose.Finance.dll용 xmldocmd에 의해 생성됨 -->
