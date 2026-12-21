---
title: "PayeeSyncResponse"
second_title: "Aspose.Finance .NET için API Referansı"
description: "Alıcı listesi senkronizasyon yanıtı sınıfı."
type: docs
weight: 1020
url: /tr/net/aspose.finance.ofx.billpay/payeesyncresponse/
---
## PayeeSyncResponse class

Alıcı listesi senkronizasyon yanıtı sınıfı.

```csharp
public class PayeeSyncResponse : AbstractSyncResponse
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [PayeeSyncResponse](payeesyncresponse)() | Yeni bir [`PayeeSyncResponse`](../payeesyncresponse) sınıfı örneği oluşturur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Evet, eğer senkronizasyon isteğindeki belirteç sunucunun tarih tablosundaki en eski girdiden daha eskiyse. Bu durumda bazı yanıtlar kaybolmuştur. Hayır, eğer senkronizasyon isteğindeki belirteç sunucunun tarih tablosundaki bir belirteçten daha yeni veya ona eşitse. |
| [OfxExtension](../../aspose.finance.ofx.billpay/payeesyncresponse/ofxextension) { get; set; } | `[`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype)` değerini alır veya ayarlar. |
| [PayeeTransactionResponses](../../aspose.finance.ofx.billpay/payeesyncresponse/payeetransactionresponses) { get; set; } | [`PayeeTransactionResponse`](../payeetransactionresponse) koleksiyonunu alır veya ayarlar. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Yeni senkronizasyon belirtecini alır veya ayarlar. |

### Ayrıca Bakınız

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- DÜZENLEMEYİN: xmldocmd tarafından oluşturuldu Aspose.Finance.dll için -->
