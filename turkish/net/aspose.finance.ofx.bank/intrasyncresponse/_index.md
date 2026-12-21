---
title: "IntraSyncResponse"
second_title: "Aspose.Finance .NET için API Referansı"
description: "Bankalar arası işlem senkronizasyon yanıt sınıfı."
type: docs
weight: 500
url: /tr/net/aspose.finance.ofx.bank/intrasyncresponse/
---
## IntraSyncResponse class

Bankalar arası işlem senkronizasyon yanıt sınıfı.

```csharp
public class IntraSyncResponse : AbstractSyncResponse
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [IntraSyncResponse](intrasyncresponse)() | Yeni bir [`IntraSyncResponse`](../intrasyncresponse) sınıfı örneği oluşturur. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/intrasyncresponse/accountfrom) { get; set; } | Alır veya ayarlar [`BankAccount`](../../aspose.finance.ofx/bankaccount), [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) veya [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [IntraTransactionResponses](../../aspose.finance.ofx.bank/intrasyncresponse/intratransactionresponses) { get; set; } | [`IntraTransactionResponse`](../intratransactionresponse) koleksiyonunu alır veya ayarlar. |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Evet, eğer senkronizasyon isteğindeki belirteç sunucunun tarih tablosundaki en eski girdiden daha eskiyse. Bu durumda bazı yanıtlar kaybolmuştur. Hayır, eğer senkronizasyon isteğindeki belirteç sunucunun tarih tablosundaki bir belirteçten daha yeni veya ona eşitse. |
| [OfxExtension](../../aspose.finance.ofx.bank/intrasyncresponse/ofxextension) { get; set; } | `[`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype)` değerini alır veya ayarlar. |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Yeni senkronizasyon belirtecini alır veya ayarlar. |

### Ayrıca Bakınız

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- DÜZENLEMEYİN: xmldocmd tarafından oluşturuldu Aspose.Finance.dll için -->
