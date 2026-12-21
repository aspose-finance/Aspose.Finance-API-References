---
title: "BillPayMessageSetV1"
second_title: "Aspose.Finance .NET के लिए API संदर्भ"
description: "बिल भुगतान संदेश सेट का संस्करण 1।"
type: docs
weight: 4420
url: /hi/net/aspose.finance.ofx.profile/billpaymessagesetv1/
---
## BillPayMessageSetV1 class

बिल भुगतान संदेश सेट का संस्करण 1।

```csharp
public class BillPayMessageSetV1 : AbstractMessageSetVersion
```

## कन्स्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [BillPayMessageSetV1](billpaymessagesetv1)() | [`BillPayMessageSetV1`](../billpaymessagesetv1) क्लास का नया उदाहरण प्रारंभ करता है। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
| [BillPresentmentContext](../../aspose.finance.ofx.profile/billpaymessagesetv1/billpresentmentcontext) { get; set; } | भुगतान प्रदाता बिल प्रस्तुति संदर्भ जानकारी को भुगतान संचालन में समर्थन करता है या नहीं, इसे प्राप्त करता है या सेट करता है। |
| [CanAddPayee](../../aspose.finance.ofx.profile/billpaymessagesetv1/canaddpayee) { get; set; } | उपयोगकर्ता को प्राप्तकर्ता जोड़ने की अनुमति है या नहीं, इसे प्राप्त करता है या सेट करता है। यदि false है, तो उपयोगकर्ता को केवल उन प्राप्तकर्ताओं तक सीमित किया जाता है जो भुगतान प्रणाली द्वारा उपयोगकर्ता की प्राप्तकर्ता सूची में जोड़े गए हैं। |
| [CanModificationModels](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationmodels) { get; set; } | मॉडलों में संशोधन की अनुमति है या नहीं, इसे प्राप्त करता है या सेट करता है। |
| [CanModificationPayments](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationpayments) { get; set; } | भुगतान में संशोधन की अनुमति है या नहीं, इसे प्राप्त करता है या सेट करता है। |
| [DaysWithdrawal](../../aspose.finance.ofx.profile/billpaymessagesetv1/dayswithdrawal) { get; set; } | निकासी तिथि के ऑफ़सेट को प्राप्त करता है या सेट करता है। |
| [DefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/defaultdaystopay) { get; set; } | चेक द्वारा भुगतान करने के लिए (स्थानांतरण को छोड़कर) डिफ़ॉल्ट दिनों की संख्या को प्राप्त करता है या सेट करता है। |
| [DifferentFirstPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentfirstpayment) { get; set; } | मॉडल द्वारा उत्पन्न पहले भुगतान के लिए अलग राशि निर्दिष्ट करने के समर्थन को प्राप्त करता है या सेट करता है। |
| [DifferentLastPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentlastpayment) { get; set; } | मॉडल द्वारा उत्पन्न अंतिम भुगतान के लिए अलग राशि निर्दिष्ट करने के समर्थन को प्राप्त करता है या सेट करता है। |
| [HasExtendedPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/hasextendedpayment) { get; set; } | !:ExtendedPayment व्यावसायिक भुगतान को समर्थन करता है या नहीं, इसे प्राप्त करता है या सेट करता है। |
| [MessageSetCore](../../aspose.finance.ofx.profile/abstractmessagesetversion/messagesetcore) { get; set; } | प्राप्त करता है या सेट करता है [`MessageSetCore`](../abstractmessagesetversion/messagesetcore)। |
| [ModelWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/modelwindow) { get; set; } | मॉडल विंडो को प्राप्त करता है या सेट करता है; वह दिनों की संख्या जिसके पहले आवर्ती लेनदेन को प्रोसेस करने के लिए शेड्यूल किया जाता है और सिस्टम पर इंस्टैंसिएट किया जाता है। |
| [PaymentByAddress](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbyaddress) { get; set; } | बिलिंग पते द्वारा पहचाने गए प्राप्तकर्ताओं को भुगतान करने का समर्थन करता है या नहीं, अर्थात् [`Payee`](../../aspose.finance.ofx/payee), इसे प्राप्त करता है या सेट करता है। |
| [PaymentByPayeeId](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbypayeeid) { get; set; } | सर्वर द्वारा प्रदान किए गए पेयी आईडी द्वारा पहचाने गए प्राप्तकर्ताओं को भुगतान करने का समर्थन करता है या नहीं, इसे प्राप्त करता है या सेट करता है। |
| [PaymentByTransfer](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbytransfer) { get; set; } | गंतव्य खाते द्वारा पहचाने गए प्राप्तकर्ताओं को भुगतान करने की स्थिति को प्राप्त करता है या सेट करता है। |
| [PostProcessWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/postprocesswindow) { get; set; } | लेनदेन प्रोसेस होने के बाद वह दिनों की संख्या जिसे स्थिति पूछताछ के लिए उपलब्ध किया जा सकता है, इसे प्राप्त करता है या सेट करता है। |
| [ProcessingDaysOffs](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingdaysoffs) { get; set; } | सप्ताह के उन दिनों को प्राप्त करता है या सेट करता है जिनमें कोई प्रोसेसिंग नहीं होती। |
| [ProcessingEndTime](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingendtime) { get; set; } | उस दिन की प्रोसेसिंग समाप्त होने के समय को प्राप्त करता है या सेट करता है। |
| [StatusViaMods](../../aspose.finance.ofx.profile/billpaymessagesetv1/statusviamods) { get; set; } | यदि सत्य है, तो सर्वर !:PaymentModResponse संदेश के माध्यम से सर्वर-प्रारंभित भुगतान स्थिति परिवर्तन के संचार का समर्थन करता है। |
| [TransferDaysWithdraw](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdayswithdraw) { get; set; } | प्रोसेसिंग तिथि से पहले उन दिनों की संख्या को प्राप्त करता है या सेट करता है जिनमें फंड्स को स्थानांतरण द्वारा भुगतान के लिए निकाला जाता है। |
| [TransferDefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdefaultdaystopay) { get; set; } | स्थानांतरण द्वारा भुगतान करने के लिए डिफ़ॉल्ट दिनों की संख्या को प्राप्त करता है या सेट करता है। |

### साथ ही देखें

* class [AbstractMessageSetVersion](../abstractmessagesetversion)
* namespace [Aspose.Finance.Ofx.Profile](../../aspose.finance.ofx.profile)
* assembly [Aspose.Finance](../../)

<!-- संपादित न करें: xmldocmd द्वारा उत्पन्न Aspose.Finance.dll के लिए -->
