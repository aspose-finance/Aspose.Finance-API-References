---
title: "StatementTransaction"
second_title: "Aspose.Finance .NET için API Referansı"
description: "Bu sınıf tek bir işlemi tanımlar. İşlemin türünü ve gönderildiği tarihi belirler. Sınıf ayrıca müşterinin işlemi, çek numarasını, lehtar adını ve notu tanımasına yardımcı olacak ek bilgiler sağlayabilir. İşlem, bir Standard Industrial Code içerebilir ve müşteri bu kodu işlemi sınıflandırmak için kullanabilir."
type: docs
weight: 5730
url: /tr/net/aspose.finance.ofx/statementtransaction/
---
## StatementTransaction class

Bu sınıf tek bir işlemi tanımlar. İşlemin türünü ve gönderildiği tarihi belirler. Sınıf ayrıca müşterinin işlemi tanımasına yardımcı olacak ek bilgiler sağlayabilir: çek numarası, alıcı adı ve not. İşlem, müşterinin işlemi sınıflandırmak için kullanabileceği bir Standart Endüstri Kodu içerebilir.

```csharp
public class StatementTransaction
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [StatementTransaction](statementtransaction)() | Yeni bir [`StatementTransaction`](../statementtransaction) sınıfının örneğini başlatır. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [AccountTo](../../aspose.finance.ofx/statementtransaction/accountto) { get; set; } | [`BankAccount`](../bankaccount) veya [`CreditCardAccount`](../creditcardaccount) hesabını alır veya ayarlar. |
| [AvailableDate](../../aspose.finance.ofx/statementtransaction/availabledate) { get; set; } | Fonların kullanılabilir olduğu tarihi (değer tarihi) alır veya ayarlar. |
| [CheckNumber](../../aspose.finance.ofx/statementtransaction/checknumber) { get; set; } | Çek numarasını alır veya ayarlar. |
| [CorrectFinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/correctfinancialinstitutiontransactionid) { get; set; } | Düzeltilmiş işlem kimliğini alır veya ayarlar. Mevcutsa, bu kayıt tarafından düzeltilen daha önce gönderilmiş bir işlemin FinancialInstitutionTransactionId'si. |
| [CorrectiveAction](../../aspose.finance.ofx/statementtransaction/correctiveaction) { get; set; } | Düzeltici eylemi alır veya ayarlar. |
| [Currency](../../aspose.finance.ofx/statementtransaction/currency) { get; set; } | [`Currency`](./currency) öğesini alır veya ayarlar. |
| [ExtendedName](../../aspose.finance.ofx/statementtransaction/extendedname) { get; set; } | Alacaklı/işlem açıklamasının genişletilmiş adını alır veya ayarlar. |
| [FinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/financialinstitutiontransactionid) { get; set; } | Finansal kurum tarafından verilen işlem kimliğini alır veya ayarlar. |
| [ImageDatas](../../aspose.finance.ofx/statementtransaction/imagedatas) { get; set; } | [`ImageData`](../imagedata) koleksiyonunu alır veya ayarlar. |
| [Investment401kSource](../../aspose.finance.ofx/statementtransaction/investment401ksource) { get; set; } | Bu işlem için nakit kaynağını alır veya ayarlar. |
| [Memo](../../aspose.finance.ofx/statementtransaction/memo) { get; set; } | Ek bilgileri alır veya ayarlar. |
| [Name](../../aspose.finance.ofx/statementtransaction/name) { get; set; } | Alacaklı adını veya işlem açıklamasını alır veya ayarlar. |
| [OriginCurrency](../../aspose.finance.ofx/statementtransaction/origincurrency) { get; set; } | Kökeni [`Currency`](./currency) alır veya ayarlar. |
| [Payee](../../aspose.finance.ofx/statementtransaction/payee) { get; set; } | [`Payee`](./payee) öğesini alır veya ayarlar. |
| [PayeeId](../../aspose.finance.ofx/statementtransaction/payeeid) { get; set; } | Lehtar kimliğini mevcutsa alır veya ayarlar. |
| [PostedDate](../../aspose.finance.ofx/statementtransaction/posteddate) { get; set; } | İşlemin hesaba gönderildiği tarihi alır veya ayarlar. |
| [ReferenceNumber](../../aspose.finance.ofx/statementtransaction/referencenumber) { get; set; } | İşlemi benzersiz şekilde tanımlayan referans numarasını alır veya ayarlar. |
| [ServerTransactionId](../../aspose.finance.ofx/statementtransaction/servertransactionid) { get; set; } | Sunucu tarafından atanan işlem kimliğini alır veya ayarlar. |
| [StandardIndustrialCode](../../aspose.finance.ofx/statementtransaction/standardindustrialcode) { get; set; } | Standard Industrial Code'u alır veya ayarlar. |
| [TransactionAmount](../../aspose.finance.ofx/statementtransaction/transactionamount) { get; set; } | İşlem tutarını alır veya ayarlar. |
| [TransactionType](../../aspose.finance.ofx/statementtransaction/transactiontype) { get; set; } | İşlem tipini alır veya ayarlar. |
| [UserDate](../../aspose.finance.ofx/statementtransaction/userdate) { get; set; } | Kullanıcının işlemi başlattığı tarihi, biliniyorsa, alır veya ayarlar. |

### Ayrıca Bakınız

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- DÜZENLEMEYİN: xmldocmd tarafından oluşturuldu Aspose.Finance.dll için -->
