---
title: "BillStatusCodeEnum"
second_title: "مرجع API لـ Aspose.Finance لـ .NET"
description: "تعداد رمز حالة الفاتورة."
type: docs
weight: 1470
url: /ar/net/aspose.finance.ofx.billerdelivery/billstatuscodeenum/
---
## BillStatusCodeEnum enumeration

تعداد رمز حالة الفاتورة.

```csharp
public enum BillStatusCodeEnum
```

### القيم

| الاسم | القيمة | الوصف |
| --- | --- | --- |
| WITHDRAWN | `0` | المُصدر أو الناشر لم يعد يرغب في عرض هذه الفاتورة. |
| UNDELIVERABLE | `1` | فشلت محاولات تسليم هذه الفاتورة للمستهلك في الوقت المناسب. عادةً لا يُستخدم هذا الحالة عند تقديم فاتورة للمستهلك. ومع ذلك، تغطي الإشعارات التي تستخدم هذه الحالة العديد من الحالات المفيدة. |
| NEW | `2` | لم يرسل الخادم الفاتورة إلى العميل أو وكيل العميل. هذا هو رمز الحالة الأولي للفاتورة. |
| DELIVERED | `3` | أرسل الخادم الفاتورة إلى عميل أو وكيل عميل. |
| VIEWED | `4` | العميل قد رأى الفاتورة. يعني الحالة السابقة هي DELIVERED. |
| RETIRED | `5` | العميل لم يعد يرغب في رؤية هذه الفاتورة. يعني الحالة السابقة هي DELIVERED. |

### انظر أيضًا

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- لا تقم بالتعديل: تم الإنشاء بواسطة xmldocmd لـ Aspose.Finance.dll -->
