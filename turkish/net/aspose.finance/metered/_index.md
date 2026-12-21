---
title: "Ölçümlü"
second_title: "Aspose.Finance .NET için API Referansı"
description: "Ölçülen anahtarı ayarlamak için yöntemler sağlar."
type: docs
weight: 20
url: /tr/net/aspose.finance/metered/
---
## Metered class

Ölçülen anahtarı ayarlamak için yöntemler sağlar.

```csharp
public class Metered
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Metered](metered)() | Bu sınıfın yeni bir örneğini başlatır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [SetMeteredKey](../../aspose.finance/metered/setmeteredkey)(string, string) | Ölçümlü genel ve özel anahtarı ayarlar |
| static [GetConsumptionCredit](../../aspose.finance/metered/getconsumptioncredit)() | Tüketim kredisini alır |
| static [GetConsumptionQuantity](../../aspose.finance/metered/getconsumptionquantity)() | Tüketim dosya boyutunu alır |

### Örnekler

Bu örnekte, ölçümlü genel ve özel anahtarın ayarlanması denenecek

```csharp
[C#]

Metered matered = new Metered();
matered.SetMeteredKey("PublicKey", "PrivateKey");


[Visual Basic]

Dim matered As Metered = New Metered
matered.SetMeteredKey("PublicKey", "PrivateKey")
```

bileşen jar dosyası:

```csharp
Metered matered = new Metered();
matered.setMeteredKey("PublicKey", "PrivateKey");
```

### Ayrıca Bakınız

* namespace [Aspose.Finance](../../aspose.finance)
* assembly [Aspose.Finance](../../)

<!-- DÜZENLEMEYİN: xmldocmd tarafından oluşturuldu Aspose.Finance.dll için -->
