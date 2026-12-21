---
title: "StatementTransaction"
second_title: "Aspose.Finance .NET के लिए API संदर्भ"
description: "यह क्लास एकल लेनदेन का वर्णन करती है। यह लेनदेन के प्रकार और पोस्ट किए जाने की तिथि की पहचान करती है। क्लास अतिरिक्त जानकारी भी प्रदान कर सकती है जिससे ग्राहक लेनदेन, चेक नंबर, प्राप्तकर्ता का नाम और मेमो को पहचान सके। लेनदेन में एक मानक औद्योगिक कोड हो सकता है जिसे क्लाइंट लेनदेन को वर्गीकृत करने के लिए उपयोग कर सकता है।"
type: docs
weight: 5730
url: /hi/net/aspose.finance.ofx/statementtransaction/
---
## StatementTransaction class

यह वर्ग एकल लेनदेन का वर्णन करता है। यह लेनदेन के प्रकार और उसकी पोस्टिंग तिथि की पहचान करता है। वर्ग अतिरिक्त जानकारी भी प्रदान कर सकता है जिससे ग्राहक लेनदेन को पहचान सके: चेक नंबर, भुगतानकर्ता का नाम, और मेमो। लेनदेन में एक स्टैंडर्ड इंडस्ट्रियल कोड हो सकता है जिसे क्लाइंट लेनदेन को वर्गीकृत करने के लिए उपयोग कर सकता है।

```csharp
public class StatementTransaction
```

## कन्स्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [StatementTransaction](statementtransaction)() | एक नया उदाहरण आरंभ करता है [`StatementTransaction`](../statementtransaction) क्लास का। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [AccountTo](../../aspose.finance.ofx/statementtransaction/accountto) { get; set; } | [`BankAccount`](../bankaccount) या [`CreditCardAccount`](../creditcardaccount) के खाते को प्राप्त करता है या सेट करता है। |
| [AvailableDate](../../aspose.finance.ofx/statementtransaction/availabledate) { get; set; } | धन उपलब्ध होने की तिथि (वैल्यू डेट) को प्राप्त करता है या सेट करता है। |
| [CheckNumber](../../aspose.finance.ofx/statementtransaction/checknumber) { get; set; } | प्राप्त करता है या सेट करता है चेक नंबर। |
| [CorrectFinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/correctfinancialinstitutiontransactionid) { get; set; } | सुधारित लेनदेन आईडी को प्राप्त करता है या सेट करता है। यदि मौजूद है, तो यह रिकॉर्ड द्वारा सुधारे गए पहले भेजे गए लेनदेन का FinancialInstitutionTransactionId होता है। |
| [CorrectiveAction](../../aspose.finance.ofx/statementtransaction/correctiveaction) { get; set; } | प्राप्त करता है या सेट करता है सुधारात्मक कार्रवाई। |
| [Currency](../../aspose.finance.ofx/statementtransaction/currency) { get; set; } | [`Currency`](./currency) को प्राप्त करता है या सेट करता है। |
| [ExtendedName](../../aspose.finance.ofx/statementtransaction/extendedname) { get; set; } | प्राप्त करता है या सेट करता है प्राप्तकर्ता का विस्तारित नाम या लेनदेन का विवरण। |
| [FinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/financialinstitutiontransactionid) { get; set; } | प्राप्त करता है या सेट करता है वित्तीय संस्थान द्वारा जारी किया गया लेनदेन ID। |
| [ImageDatas](../../aspose.finance.ofx/statementtransaction/imagedatas) { get; set; } | [`ImageData`](../imagedata) का संग्रह प्राप्त करता है या सेट करता है। |
| [Investment401kSource](../../aspose.finance.ofx/statementtransaction/investment401ksource) { get; set; } | इस लेनदेन के लिए नकदी स्रोत को प्राप्त करता है या सेट करता है। |
| [Memo](../../aspose.finance.ofx/statementtransaction/memo) { get; set; } | प्राप्त करता है या सेट करता है अतिरिक्त जानकारी। |
| [Name](../../aspose.finance.ofx/statementtransaction/name) { get; set; } | प्राप्त करता है या सेट करता है प्राप्तकर्ता का नाम या लेनदेन का विवरण। |
| [OriginCurrency](../../aspose.finance.ofx/statementtransaction/origincurrency) { get; set; } | मूल [`Currency`](./currency) को प्राप्त करता है या सेट करता है। |
| [Payee](../../aspose.finance.ofx/statementtransaction/payee) { get; set; } | [`Payee`](./payee) को प्राप्त करता है या सेट करता है। |
| [PayeeId](../../aspose.finance.ofx/statementtransaction/payeeid) { get; set; } | यदि उपलब्ध हो तो प्राप्तकर्ता पहचानकर्ता को प्राप्त करता है या सेट करता है। |
| [PostedDate](../../aspose.finance.ofx/statementtransaction/posteddate) { get; set; } | प्राप्त करता है या सेट करता है वह तिथि जब लेनदेन खाते में पोस्ट किया गया। |
| [ReferenceNumber](../../aspose.finance.ofx/statementtransaction/referencenumber) { get; set; } | लेन‑देन को विशिष्ट रूप से पहचानने वाले संदर्भ संख्या को प्राप्त करता है या सेट करता है। |
| [ServerTransactionId](../../aspose.finance.ofx/statementtransaction/servertransactionid) { get; set; } | सर्वर द्वारा निर्धारित लेन‑देन आईडी को प्राप्त करता है या सेट करता है। |
| [StandardIndustrialCode](../../aspose.finance.ofx/statementtransaction/standardindustrialcode) { get; set; } | Standard Industrial Code को प्राप्त करता है या सेट करता है। |
| [TransactionAmount](../../aspose.finance.ofx/statementtransaction/transactionamount) { get; set; } | लेन‑देन की राशि को प्राप्त करता है या सेट करता है। |
| [TransactionType](../../aspose.finance.ofx/statementtransaction/transactiontype) { get; set; } | लेनदेन प्रकार को प्राप्त करता है या सेट करता है। |
| [UserDate](../../aspose.finance.ofx/statementtransaction/userdate) { get; set; } | यदि ज्ञात हो तो उपयोगकर्ता द्वारा शुरू किए गए लेन‑देन की तिथि को प्राप्त करता है या सेट करता है। |

### साथ ही देखें

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- संपादित न करें: xmldocmd द्वारा उत्पन्न Aspose.Finance.dll के लिए -->
