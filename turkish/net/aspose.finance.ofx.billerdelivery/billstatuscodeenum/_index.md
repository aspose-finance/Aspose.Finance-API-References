---
title: "BillStatusCodeEnum"
second_title: "Aspose.Finance .NET için API Referansı"
description: "Fatura durumu kodu enum."
type: docs
weight: 1470
url: /tr/net/aspose.finance.ofx.billerdelivery/billstatuscodeenum/
---
## BillStatusCodeEnum enumeration

Fatura durumu kodu enum.

```csharp
public enum BillStatusCodeEnum
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| WITHDRAWN | `0` | Fatura kesen veya yayıncı artık bu faturanın görüntülenmesini istemiyor. |
| UNDELIVERABLE | `1` | Bu faturayı tüketiciye zamanında teslim etme girişimleri başarısız oldu. Bu durum genellikle bir faturayı tüketiciye sunarken kullanılmaz. Ancak, bu durumu kullanan bildirimler birçok yararlı durumu kapsar. |
| NEW | `2` | Sunucu faturayı ne istemciye ne de istemci vekiline göndermedi. Bu, bir faturanın başlangıç durum kodudur. |
| DELIVERED | `3` | Sunucu faturayı bir istemciye ya da istemci vekiline gönderdi. |
| VIEWED | `4` | Müşteri faturayı gördü. Önceki durumun DELIVERED olduğunu gösterir. |
| RETIRED | `5` | Müşteri artık bu faturayı görmek istemiyor. Önceki durumun DELIVERED olduğunu gösterir. |

### Ayrıca Bakınız

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- DÜZENLEMEYİN: xmldocmd tarafından oluşturuldu Aspose.Finance.dll için -->
