---
title: "RecurringPaymentSyncResponse"
second_title: "مرجع API لـ Aspose.Finance لـ .NET"
description: "فئة استجابة مزامنة الدفع المتكرر."
type: docs
weight: 1350
url: /ar/net/aspose.finance.ofx.billpay/recurringpaymentsyncresponse/
---
## RecurringPaymentSyncResponse class

فئة استجابة مزامنة الدفع المتكرر.

```csharp
public class RecurringPaymentSyncResponse : AbstractSyncResponse
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [RecurringPaymentSyncResponse](recurringpaymentsyncresponse)() | ينشئ مثيلاً جديداً من الفئة [`RecurringPaymentSyncResponse`](../recurringpaymentsyncresponse) class. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [BankAccountFrom](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/bankaccountfrom) { get; set; } | يحصل أو يعيّن المصدر من [`BankAccount`](../../aspose.finance.ofx/bankaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | نعم إذا كان الرمز في طلب المزامنة أقدم من أقدم إدخال في جدول سجل الخادم. في هذه الحالة، فقد فقدت بعض الاستجابات. لا إذا كان الرمز في طلب المزامنة أحدث أو يطابق رمزًا في جدول سجل الخادم. |
| [OfxExtension](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/ofxextension) { get; set; } | يحصل أو يضبط [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [RecurringPaymentTransactionResponses](../../aspose.finance.ofx.billpay/recurringpaymentsyncresponse/recurringpaymenttransactionresponses) { get; set; } | يحصل أو يعيّن مجموعة الـ[`RecurringPaymentTransactionResponse`](../recurringpaymenttransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | يحصل أو يضبط رمز المزامنة الجديد. |

### انظر أيضًا

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- لا تقم بالتعديل: تم الإنشاء بواسطة xmldocmd لـ Aspose.Finance.dll -->
