---
title: "PayeeSyncResponse"
second_title: "مرجع API لـ Aspose.Finance لـ .NET"
description: "فئة استجابة مزامنة قائمة المستفيدين."
type: docs
weight: 1020
url: /ar/net/aspose.finance.ofx.billpay/payeesyncresponse/
---
## PayeeSyncResponse class

فئة استجابة مزامنة قائمة المستفيدين.

```csharp
public class PayeeSyncResponse : AbstractSyncResponse
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [PayeeSyncResponse](payeesyncresponse)() | ينشئ مثيلاً جديداً من الفئة [`PayeeSyncResponse`](../payeesyncresponse) class. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | نعم إذا كان الرمز في طلب المزامنة أقدم من أقدم إدخال في جدول سجل الخادم. في هذه الحالة، فقد فقدت بعض الاستجابات. لا إذا كان الرمز في طلب المزامنة أحدث أو يطابق رمزًا في جدول سجل الخادم. |
| [OfxExtension](../../aspose.finance.ofx.billpay/payeesyncresponse/ofxextension) { get; set; } | يحصل أو يضبط [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [PayeeTransactionResponses](../../aspose.finance.ofx.billpay/payeesyncresponse/payeetransactionresponses) { get; set; } | يحصل أو يعيّن مجموعة الـ[`PayeeTransactionResponse`](../payeetransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | يحصل أو يضبط رمز المزامنة الجديد. |

### انظر أيضًا

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- لا تقم بالتعديل: تم الإنشاء بواسطة xmldocmd لـ Aspose.Finance.dll -->
