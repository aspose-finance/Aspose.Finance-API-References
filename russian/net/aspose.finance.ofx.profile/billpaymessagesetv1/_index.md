---
title: "BillPayMessageSetV1"
second_title: "Aspose.Finance для .NET справочник API"
description: "Версия 1 набора сообщений оплаты счетов."
type: docs
weight: 4420
url: /ru/net/aspose.finance.ofx.profile/billpaymessagesetv1/
---
## BillPayMessageSetV1 class

Версия 1 набора сообщений оплаты счетов.

```csharp
public class BillPayMessageSetV1 : AbstractMessageSetVersion
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [BillPayMessageSetV1](billpaymessagesetv1)() | Инициализирует новый экземпляр класса [`BillPayMessageSetV1`](../billpaymessagesetv1). |

## Свойства

| Имя | Описание |
| --- | --- |
| [BillPresentmentContext](../../aspose.finance.ofx.profile/billpaymessagesetv1/billpresentmentcontext) { get; set; } | Получает или задает, поддерживает ли платежный провайдер информацию о контексте представления счета в операциях оплаты. |
| [CanAddPayee](../../aspose.finance.ofx.profile/billpaymessagesetv1/canaddpayee) { get; set; } | Получает или задает, может ли пользователь добавлять получателей. Если false, пользователь ограничен получателями, добавленными в список получателей пользователя платёжной системой. |
| [CanModificationModels](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationmodels) { get; set; } | Получает или задает, разрешает ли модификацию моделей. |
| [CanModificationPayments](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationpayments) { get; set; } | Получает или задает, разрешает ли модификацию платежей. |
| [DaysWithdrawal](../../aspose.finance.ofx.profile/billpaymessagesetv1/dayswithdrawal) { get; set; } | Получает или задает смещение к дате вывода средств. |
| [DefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/defaultdaystopay) { get; set; } | Получает или задает количество дней по умолчанию для оплаты чеком (за исключением перевода). |
| [DifferentFirstPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentfirstpayment) { get; set; } | Получает или задает, поддерживается ли указание иной суммы для первого платежа, генерируемого моделью |
| [DifferentLastPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentlastpayment) { get; set; } | Получает или задает, поддерживается ли указание иной суммы для последнего платежа, генерируемого моделью |
| [HasExtendedPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/hasextendedpayment) { get; set; } | Получает или задает, поддерживает ли бизнес‑платеж !:ExtendedPayment. |
| [MessageSetCore](../../aspose.finance.ofx.profile/abstractmessagesetversion/messagesetcore) { get; set; } | Получает или задает [`MessageSetCore`](../abstractmessagesetversion/messagesetcore). |
| [ModelWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/modelwindow) { get; set; } | Получает или задает окно модели; количество дней до запланированной обработки повторяющейся транзакции, когда она создаётся в системе. |
| [PaymentByAddress](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbyaddress) { get; set; } | Получает или задает, поддерживает ли платежи получателям, идентифицированным по платежному адресу, то есть [`Payee`](../../aspose.finance.ofx/payee). |
| [PaymentByPayeeId](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbypayeeid) { get; set; } | Получает или задает, поддерживает ли платежи получателям, идентифицированным по ID получателя, предоставленному сервером. |
| [PaymentByTransfer](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbytransfer) { get; set; } | Получает или задает, поддерживаются ли платежи получателям, идентифицированным по целевому счёту |
| [PostProcessWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/postprocesswindow) { get; set; } | Получает или задает количество дней после обработки транзакции, в течение которых она доступна для запросов статуса. |
| [ProcessingDaysOffs](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingdaysoffs) { get; set; } | Получает или задает дни недели, в которые не происходит обработка. |
| [ProcessingEndTime](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingendtime) { get; set; } | Получает или задает время суток, когда заканчивается обработка дня. |
| [StatusViaMods](../../aspose.finance.ofx.profile/billpaymessagesetv1/statusviamods) { get; set; } | Если true, сервер поддерживает передачу изменений статуса платежа, инициированных сервером, с помощью сообщения !:PaymentModResponse. |
| [TransferDaysWithdraw](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdayswithdraw) { get; set; } | Получает или задает количество дней до даты обработки, когда средства списываются для оплаты переводом. |
| [TransferDefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdefaultdaystopay) { get; set; } | Получает или задает количество дней по умолчанию для оплаты переводом. |

### См. также

* class [AbstractMessageSetVersion](../abstractmessagesetversion)
* namespace [Aspose.Finance.Ofx.Profile](../../aspose.finance.ofx.profile)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
