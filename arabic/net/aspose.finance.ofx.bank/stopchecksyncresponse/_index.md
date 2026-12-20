---
title: "StopCheckSyncResponse"
second_title: "مرجع API لـ Aspose.Finance لـ .NET"
description: "فئة استجابة مزامنة إيقاف الفحص."
type: docs
weight: 750
url: /ar/net/aspose.finance.ofx.bank/stopchecksyncresponse/
---
## StopCheckSyncResponse class

فئة استجابة مزامنة إيقاف الفحص.

```csharp
public class StopCheckSyncResponse : AbstractSyncResponse
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [StopCheckSyncResponse](stopchecksyncresponse)() | يُنشئ مثيلاً جديدًا من [`StopCheckSyncResponse`](../stopchecksyncresponse) فئة. |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [BankAccountFrom](../../aspose.finance.ofx.bank/stopchecksyncresponse/bankaccountfrom) { get; set; } | يحصل أو يعيّن المصدر من [`BankAccount`](../../aspose.finance.ofx/bankaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | نعم إذا كان الرمز في طلب المزامنة أقدم من أقدم إدخال في جدول سجل الخادم. في هذه الحالة، فقد فقدت بعض الاستجابات. لا إذا كان الرمز في طلب المزامنة أحدث أو يطابق رمزًا في جدول سجل الخادم. |
| [OfxExtension](../../aspose.finance.ofx.bank/stopchecksyncresponse/ofxextension) { get; set; } | يحصل أو يضبط [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [StopCheckTransactionResponses](../../aspose.finance.ofx.bank/stopchecksyncresponse/stopchecktransactionresponses) { get; set; } | يحصل أو يضبط مجموعة من [`StopCheckTransactionResponse`](../stopchecktransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | يحصل أو يضبط رمز المزامنة الجديد. |

### انظر أيضًا

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- لا تقم بالتعديل: تم الإنشاء بواسطة xmldocmd لـ Aspose.Finance.dll -->
