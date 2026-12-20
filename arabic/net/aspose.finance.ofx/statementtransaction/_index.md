---
title: "StatementTransaction"
second_title: "مرجع API لـ Aspose.Finance لـ .NET"
description: "تصف هذه الفئة معاملة واحدة. تحدد نوع المعاملة وتاريخ نشرها. يمكن للفئة أيضاً توفير معلومات إضافية لمساعدة العميل على التعرف على المعاملة، رقم الشيك، اسم المستفيد والمذكرة. يمكن أن تحتوي المعاملة على رمز صناعي قياسي يمكن للعميل استخدامه لتصنيف المعاملة."
type: docs
weight: 5730
url: /ar/net/aspose.finance.ofx/statementtransaction/
---
## StatementTransaction class

هذه الفئة تصف معاملة واحدة. إنها تحدد نوع المعاملة وتاريخ نشرها. يمكن للفئة أيضًا توفير معلومات إضافية لمساعدة العميل على التعرف على المعاملة: رقم الشيك، اسم المستفيد، والمذكرة. يمكن أن تحتوي المعاملة على رمز الصناعة القياسي الذي يمكن للعميل استخدامه لتصنيف المعاملة.

```csharp
public class StatementTransaction
```

## المنشئات

| الاسم | الوصف |
| --- | --- |
| [StatementTransaction](statementtransaction)() | ينشئ مثيلاً جديداً من الفئة [`StatementTransaction`](../statementtransaction). |

## الخصائص

| الاسم | الوصف |
| --- | --- |
| [AccountTo](../../aspose.finance.ofx/statementtransaction/accountto) { get; set; } | يحصل أو يعيّن حساب الوجهة، [`BankAccount`](../bankaccount) أو [`CreditCardAccount`](../creditcardaccount). |
| [AvailableDate](../../aspose.finance.ofx/statementtransaction/availabledate) { get; set; } | يحصل أو يعيّن تاريخ توفر الأموال (تاريخ القيمة). |
| [CheckNumber](../../aspose.finance.ofx/statementtransaction/checknumber) { get; set; } | الحصول أو تعيين رقم الشيك. |
| [CorrectFinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/correctfinancialinstitutiontransactionid) { get; set; } | يحصل أو يعيّن معرف المعاملة المصححة. إذا كان موجوداً، فإن FinancialInstitutionTransactionId لمعاملة سابقة تم إرسالها وتم تصحيحها بواسطة هذا السجل. |
| [CorrectiveAction](../../aspose.finance.ofx/statementtransaction/correctiveaction) { get; set; } | الحصول أو تعيين الإجراء التصحيحي. |
| [Currency](../../aspose.finance.ofx/statementtransaction/currency) { get; set; } | يحصل أو يضبط الـ [`Currency`](./currency). |
| [ExtendedName](../../aspose.finance.ofx/statementtransaction/extendedname) { get; set; } | الحصول أو تعيين الاسم الموسع للمستفيد أو وصف المعاملة. |
| [FinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/financialinstitutiontransactionid) { get; set; } | الحصول أو تعيين معرف المعاملة الصادر عن المؤسسة المالية. |
| [ImageDatas](../../aspose.finance.ofx/statementtransaction/imagedatas) { get; set; } | يحصل أو يعيّن مجموعة [`ImageData`](../imagedata). |
| [Investment401kSource](../../aspose.finance.ofx/statementtransaction/investment401ksource) { get; set; } | يحصل أو يعيّن مصدر النقود لهذه المعاملة. |
| [Memo](../../aspose.finance.ofx/statementtransaction/memo) { get; set; } | الحصول أو تعيين المعلومات الإضافية. |
| [Name](../../aspose.finance.ofx/statementtransaction/name) { get; set; } | الحصول أو تعيين اسم المستفيد أو وصف المعاملة. |
| [OriginCurrency](../../aspose.finance.ofx/statementtransaction/origincurrency) { get; set; } | يحصل أو يعيّن الأصل [`Currency`](./currency). |
| [Payee](../../aspose.finance.ofx/statementtransaction/payee) { get; set; } | يحصل أو يعيّن الـ[`Payee`](./payee). |
| [PayeeId](../../aspose.finance.ofx/statementtransaction/payeeid) { get; set; } | يحصل أو يعيّن معرف المستفيد إذا كان متاحاً. |
| [PostedDate](../../aspose.finance.ofx/statementtransaction/posteddate) { get; set; } | الحصول أو تعيين تاريخ تسجيل المعاملة في الحساب. |
| [ReferenceNumber](../../aspose.finance.ofx/statementtransaction/referencenumber) { get; set; } | الحصول أو تعيين رقم المرجع الذي يحدد المعاملة بشكل فريد. |
| [ServerTransactionId](../../aspose.finance.ofx/statementtransaction/servertransactionid) { get; set; } | الحصول أو تعيين معرّف المعاملة المخصص من الخادم. |
| [StandardIndustrialCode](../../aspose.finance.ofx/statementtransaction/standardindustrialcode) { get; set; } | يحصل أو يعيّن الرمز الصناعي القياسي. |
| [TransactionAmount](../../aspose.finance.ofx/statementtransaction/transactionamount) { get; set; } | الحصول أو تعيين مبلغ المعاملة. |
| [TransactionType](../../aspose.finance.ofx/statementtransaction/transactiontype) { get; set; } | يحصل أو يعيّن نوع المعاملة. |
| [UserDate](../../aspose.finance.ofx/statementtransaction/userdate) { get; set; } | الحصول أو تعيين تاريخ بدء المستخدم للمعاملة، إذا كان معروفًا. |

### انظر أيضًا

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- لا تقم بالتعديل: تم الإنشاء بواسطة xmldocmd لـ Aspose.Finance.dll -->
