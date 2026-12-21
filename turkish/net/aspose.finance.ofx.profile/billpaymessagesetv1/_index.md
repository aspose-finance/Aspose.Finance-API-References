---
title: "BillPayMessageSetV1"
second_title: "Aspose.Finance .NET için API Referansı"
description: "Fatura ödeme mesaj setinin sürüm 1'i."
type: docs
weight: 4420
url: /tr/net/aspose.finance.ofx.profile/billpaymessagesetv1/
---
## BillPayMessageSetV1 class

Fatura ödeme mesaj setinin sürüm 1'i.

```csharp
public class BillPayMessageSetV1 : AbstractMessageSetVersion
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [BillPayMessageSetV1](billpaymessagesetv1)() | Yeni bir [`BillPayMessageSetV1`](../billpaymessagesetv1) sınıf örneği başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [BillPresentmentContext](../../aspose.finance.ofx.profile/billpaymessagesetv1/billpresentmentcontext) { get; set; } | Ödeme sağlayıcısının ödeme işlemlerinde fatura sunum bağlamı bilgilerini destekleyip desteklemediğini alır veya ayarlar. |
| [CanAddPayee](../../aspose.finance.ofx.profile/billpaymessagesetv1/canaddpayee) { get; set; } | Kullanıcının alıcı ekleyip ekleyemeyeceğini alır veya ayarlar. false ise, kullanıcı ödeme sistemi tarafından kullanıcının alıcı listesine eklenen alıcılarla sınırlıdır. |
| [CanModificationModels](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationmodels) { get; set; } | Modellere yapılan değişikliklere izin verilip verilmeyeceğini alır veya ayarlar. |
| [CanModificationPayments](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationpayments) { get; set; } | Ödemelere yapılan değişikliklere izin verilip verilmeyeceğini alır veya ayarlar. |
| [DaysWithdrawal](../../aspose.finance.ofx.profile/billpaymessagesetv1/dayswithdrawal) { get; set; } | Para çekme tarihine olan offset'i alır veya ayarlar. |
| [DefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/defaultdaystopay) { get; set; } | Çekle ödeme yapmak için (transfer hariç) varsayılan gün sayısını alır veya ayarlar. |
| [DifferentFirstPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentfirstpayment) { get; set; } | Model tarafından oluşturulan ilk ödeme için farklı bir tutar belirtme desteğini alır veya ayarlar. |
| [DifferentLastPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentlastpayment) { get; set; } | Model tarafından oluşturulan son ödeme için farklı bir tutar belirtme desteğini alır veya ayarlar. |
| [HasExtendedPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/hasextendedpayment) { get; set; } | !:ExtendedPayment iş ödemesini destekleyip desteklemediğini alır veya ayarlar. |
| [MessageSetCore](../../aspose.finance.ofx.profile/abstractmessagesetversion/messagesetcore) { get; set; } | Alır veya ayarlar [`MessageSetCore`](../abstractmessagesetversion/messagesetcore). |
| [ModelWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/modelwindow) { get; set; } | Model penceresini alır veya ayarlar; yinelenen bir işlemin işlenmek üzere planlanmasından önce sistemde oluşturulacağı gün sayısı. |
| [PaymentByAddress](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbyaddress) { get; set; } | Faturalama adresiyle tanımlanan alıcılara ödemeleri destekleyip desteklemediğini alır veya ayarlar, yani [`Payee`](../../aspose.finance.ofx/payee). |
| [PaymentByPayeeId](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbypayeeid) { get; set; } | Sunucu tarafından sağlanan alıcı kimliğiyle tanımlanan alıcılara ödemeleri destekleyip desteklemediğini alır veya ayarlar. |
| [PaymentByTransfer](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbytransfer) { get; set; } | Hedef hesapla tanımlanan alıcılara ödemeleri alır veya ayarlar. |
| [PostProcessWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/postprocesswindow) { get; set; } | Bir işlem işlendiğinden sonra durum sorgulamaları için erişilebilir olacağı gün sayısını alır veya ayarlar. |
| [ProcessingDaysOffs](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingdaysoffs) { get; set; } | İşlem yapılmayan haftanın günlerini alır veya ayarlar. |
| [ProcessingEndTime](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingendtime) { get; set; } | Günün işlem süresinin sona erdiği zamanı alır veya ayarlar. |
| [StatusViaMods](../../aspose.finance.ofx.profile/billpaymessagesetv1/statusviamods) { get; set; } | Doğruysa, sunucu !:PaymentModResponse mesajı aracılığıyla sunucu tarafından başlatılan ödeme durumu değişikliklerinin iletişimini destekler. |
| [TransferDaysWithdraw](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdayswithdraw) { get; set; } | Transferle ödeme için fonların çekileceği işlem tarihinden önceki gün sayısını alır veya ayarlar. |
| [TransferDefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdefaultdaystopay) { get; set; } | Transferle ödeme yapmak için varsayılan gün sayısını alır veya ayarlar. |

### Ayrıca Bakınız

* class [AbstractMessageSetVersion](../abstractmessagesetversion)
* namespace [Aspose.Finance.Ofx.Profile](../../aspose.finance.ofx.profile)
* assembly [Aspose.Finance](../../)

<!-- DÜZENLEMEYİN: xmldocmd tarafından oluşturuldu Aspose.Finance.dll için -->
