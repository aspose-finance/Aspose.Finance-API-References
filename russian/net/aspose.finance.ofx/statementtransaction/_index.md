---
title: "StatementTransaction"
second_title: "Aspose.Finance для .NET справочник API"
description: "Этот класс описывает одну транзакцию. Он определяет тип транзакции и дату её публикации. Класс также может предоставлять дополнительную информацию, помогающую клиенту распознать транзакцию, номер чека, имя получателя и примечание. Транзакция может иметь Standard Industrial Code, который клиент может использовать для категоризации транзакции."
type: docs
weight: 5730
url: /ru/net/aspose.finance.ofx/statementtransaction/
---
## StatementTransaction class

Этот класс описывает одну транзакцию. Он определяет тип транзакции и дату её публикации. Класс также может предоставлять дополнительную информацию, помогающую клиенту распознать транзакцию: номер чека, имя получателя и примечание. Транзакция может иметь Стандартный отраслевой код, который клиент может использовать для классификации транзакции.

```csharp
public class StatementTransaction
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [StatementTransaction](statementtransaction)() | Инициализирует новый экземпляр класса [`StatementTransaction`](../statementtransaction). |

## Свойства

| Имя | Описание |
| --- | --- |
| [AccountTo](../../aspose.finance.ofx/statementtransaction/accountto) { get; set; } | Получает или задает целевой счёт, [`BankAccount`](../bankaccount) или [`CreditCardAccount`](../creditcardaccount). |
| [AvailableDate](../../aspose.finance.ofx/statementtransaction/availabledate) { get; set; } | Получает или задает дату доступности средств (value date). |
| [CheckNumber](../../aspose.finance.ofx/statementtransaction/checknumber) { get; set; } | Получает или задает номер чека. |
| [CorrectFinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/correctfinancialinstitutiontransactionid) { get; set; } | Получает или задает идентификатор исправленной транзакции. Если присутствует, это FinancialInstitutionTransactionId ранее отправленной транзакции, исправляемой этой записью. |
| [CorrectiveAction](../../aspose.finance.ofx/statementtransaction/correctiveaction) { get; set; } | Получает или задает корректирующее действие. |
| [Currency](../../aspose.finance.ofx/statementtransaction/currency) { get; set; } | Получает или задает [`Currency`](./currency). |
| [ExtendedName](../../aspose.finance.ofx/statementtransaction/extendedname) { get; set; } | Получает или задает расширенное имя получателя или описание транзакции. |
| [FinancialInstitutionTransactionId](../../aspose.finance.ofx/statementtransaction/financialinstitutiontransactionid) { get; set; } | Получает или задает идентификатор транзакции, выданный финансовым учреждением. |
| [ImageDatas](../../aspose.finance.ofx/statementtransaction/imagedatas) { get; set; } | Получает или задает коллекцию [`ImageData`](../imagedata). |
| [Investment401kSource](../../aspose.finance.ofx/statementtransaction/investment401ksource) { get; set; } | Получает или задает источник наличных для этой транзакции. |
| [Memo](../../aspose.finance.ofx/statementtransaction/memo) { get; set; } | Получает или задает дополнительную информацию. |
| [Name](../../aspose.finance.ofx/statementtransaction/name) { get; set; } | Получает или задает имя получателя или описание транзакции. |
| [OriginCurrency](../../aspose.finance.ofx/statementtransaction/origincurrency) { get; set; } | Получает или задает исходную [`Currency`](./currency). |
| [Payee](../../aspose.finance.ofx/statementtransaction/payee) { get; set; } | Получает или задает [`Payee`](./payee). |
| [PayeeId](../../aspose.finance.ofx/statementtransaction/payeeid) { get; set; } | Получает или задает идентификатор получателя, если доступен. |
| [PostedDate](../../aspose.finance.ofx/statementtransaction/posteddate) { get; set; } | Получает или задает дату публикации транзакции в счёт. |
| [ReferenceNumber](../../aspose.finance.ofx/statementtransaction/referencenumber) { get; set; } | Получает или задает номер ссылки, который уникально идентифицирует транзакцию. |
| [ServerTransactionId](../../aspose.finance.ofx/statementtransaction/servertransactionid) { get; set; } | Получает или задает идентификатор транзакции, назначенный сервером. |
| [StandardIndustrialCode](../../aspose.finance.ofx/statementtransaction/standardindustrialcode) { get; set; } | Получает или задает Standard Industrial Code. |
| [TransactionAmount](../../aspose.finance.ofx/statementtransaction/transactionamount) { get; set; } | Получает или задает сумму транзакции. |
| [TransactionType](../../aspose.finance.ofx/statementtransaction/transactiontype) { get; set; } | Получает или задает тип транзакции. |
| [UserDate](../../aspose.finance.ofx/statementtransaction/userdate) { get; set; } | Получает или задает дату, когда пользователь инициировал транзакцию, если известна. |

### См. также

* namespace [Aspose.Finance.Ofx](../../aspose.finance.ofx)
* assembly [Aspose.Finance](../../)

<!-- НЕ РЕДАКТИРОВАТЬ: сгенерировано xmldocmd для Aspose.Finance.dll -->
