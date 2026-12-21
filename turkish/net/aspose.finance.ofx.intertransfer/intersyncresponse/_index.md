---
title: "InterSyncResponse"
second_title: "Aspose.Finance .NET için API Referansı"
description: "Bankalararası işlem senkronizasyonu yanıtı sınıfı."
type: docs
weight: 2470
url: /tr/net/aspose.finance.ofx.intertransfer/intersyncresponse/
---
## InterSyncResponse class

Bankalararası işlem senkronizasyonu yanıtı sınıfı.

```csharp
public class InterSyncResponse : AbstractSyncResponse
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [InterSyncResponse](intersyncresponse)() | Yeni bir [`InterSyncResponse`](../intersyncresponse) sınıf örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.intertransfer/intersyncresponse/accountfrom) { get; set; } | Alır veya ayarlar [`BankAccount`](../../aspose.finance.ofx/bankaccount), [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) veya [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [InterTransactionResponses](../../aspose.finance.ofx.intertransfer/intersyncresponse/intertransactionresponses) { get; set; } | Alır veya ayarlar [`InterTransactionResponse`](../intertransactionresponse) koleksiyonunu. |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Evet, eğer senkronizasyon isteğindeki belirteç sunucunun tarih tablosundaki en eski girdiden daha eskiyse. Bu durumda bazı yanıtlar kaybolmuştur. Hayır, eğer senkronizasyon isteğindeki belirteç sunucunun tarih tablosundaki bir belirteçten daha yeni veya ona eşitse. |
| [OfxExtension](../../aspose.finance.ofx.intertransfer/intersyncresponse/ofxextension) { get; set; } | `[`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype)` değerini alır veya ayarlar. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Yeni senkronizasyon belirtecini alır veya ayarlar. |

### Ayrıca Bakınız

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.InterTransfer](../../aspose.finance.ofx.intertransfer)
* assembly [Aspose.Finance](../../)

<!-- DÜZENLEMEYİN: xmldocmd tarafından oluşturuldu Aspose.Finance.dll için -->
