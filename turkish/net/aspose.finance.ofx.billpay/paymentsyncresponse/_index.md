---
title: "PaymentSyncResponse"
second_title: "Aspose.Finance .NET için API Referansı"
description: "Ödeme senkronizasyon yanıtı sınıfı."
type: docs
weight: 1250
url: /tr/net/aspose.finance.ofx.billpay/paymentsyncresponse/
---
## PaymentSyncResponse class

Ödeme senkronizasyon yanıtı sınıfı.

```csharp
public class PaymentSyncResponse : AbstractSyncResponse
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [PaymentSyncResponse](paymentsyncresponse)() | Yeni bir [`PaymentSyncResponse`](../paymentsyncresponse) sınıfı örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [BankAccountFrom](../../aspose.finance.ofx.billpay/paymentsyncresponse/bankaccountfrom) { get; set; } | Alır veya ayarlar [`BankAccount`](../../aspose.finance.ofx/bankaccount) öğesinin göndericisini. |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Evet, eğer senkronizasyon isteğindeki belirteç sunucunun tarih tablosundaki en eski girdiden daha eskiyse. Bu durumda bazı yanıtlar kaybolmuştur. Hayır, eğer senkronizasyon isteğindeki belirteç sunucunun tarih tablosundaki bir belirteçten daha yeni veya ona eşitse. |
| [OfxExtension](../../aspose.finance.ofx.billpay/paymentsyncresponse/ofxextension) { get; set; } | `[`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype)` değerini alır veya ayarlar. |
| [PaymentTransactionResponses](../../aspose.finance.ofx.billpay/paymentsyncresponse/paymenttransactionresponses) { get; set; } | [`PaymentTransactionResponse`](../paymenttransactionresponse) koleksiyonunu alır veya ayarlar. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Yeni senkronizasyon belirtecini alır veya ayarlar. |

### Ayrıca Bakınız

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- DÜZENLEMEYİN: xmldocmd tarafından oluşturuldu Aspose.Finance.dll için -->
