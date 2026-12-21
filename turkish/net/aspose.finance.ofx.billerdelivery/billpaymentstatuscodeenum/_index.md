---
title: "BillPaymentStatusCodeEnum"
second_title: "Aspose.Finance .NET için API Referansı"
description: "Fatura ödeme durumu kodu enum."
type: docs
weight: 1440
url: /tr/net/aspose.finance.ofx.billerdelivery/billpaymentstatuscodeenum/
---
## BillPaymentStatusCodeEnum enumeration

Fatura ödeme durumu kodu enum.

```csharp
public enum BillPaymentStatusCodeEnum
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| PAIDOUTOFBAND | `0` | Bu fatura için OFX aracılığıyla durum raporlamayan bir mekanizma üzerinden bir ödeme başlatıldı. Bu durum, müşterinin faturayı doğrudan nakit veya çek ile ödediğini veya OFX üzerinden ödeme durumu raporlamayan bir mekanizma aracılığıyla elektronik ödeme başlattığını göstermek için tasarlanmıştır. |
| AUTOPAY | `1` | Fatura Keseni veya Hizmet Sağlayıcı, müşterinin ön onayı temelinde ödemeyi başlatacaktır; genellikle son tarihi belirlenmemiş “iptal edilene kadar geçerli” bir talimat olur. ABD'de bu, genellikle yinelenen ön yetkilendirilmiş ACH borçlamasıyla uygulanır, ancak bazı Fatura Kesenerleri kredi kartı üzerinden ön yetkilendirilmiş otomatik ödeme sunar. Örnekler arasında mortgage ödemelerini karşılamak için aylık kesintiler, çek hesabından kredi kartına düzenli ödemeler ve birçok hizmet sağlayıcı tarafından sunulan Otomatik Ödeme Servisi (APS) bulunur. NONE gibi, bu fatura için başlangıç ödeme durumu olabilir. |
| CANCELLED | `2` | Müşteri, daha önce planlanan ödemeyi iptal etti. |
| UNPAYABLE | `3` | Bu fatura için izin verilen ödeme araçlarından hiçbiri Ödeme Sağlayıcı tarafından desteklenmiyor. Bu, faturanın Biller Dizini girişinde izin verilen ödeme araçlarının bir alt kümesiyle ödemeyi sınırladığı durumlarda kullanılmak üzere tasarlanmıştır. Ödeme Sağlayıcı veya Fatura Keseni, kaydolma ve hesap etkinleştirmesinden sonra destekledikleri ödeme aracı türlerini değiştirmişse bu durum ortaya çıkabilir. |
| NONE | `4` | Bu fatura için ne bir ödeme planlandı ne de bir ödeme yapıldı. Bu, bir fatura için başlangıç ödeme durumu olabilir. |
| SCHEDULED | `5` | Bir ödeme planlandı, ancak bu fatura için henüz işlenmedi. |
| PROCESSED | `6` | Ödeme bu fatura için işlendi ve artık iptal edilemez. |
| POSTED | `7` | Fatura kesen, bu fatura için ödemeyi kaydetti. |

### Ayrıca Bakınız

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- DÜZENLEMEYİN: xmldocmd tarafından oluşturuldu Aspose.Finance.dll için -->
