---
title: "RecurringInterSyncResponse"
second_title: "Aspose.Finance untuk .NET Referensi API"
description: "Kelas respons sinkronisasi transaksi antarbank berulang."
type: docs
weight: 2570
url: /id/net/aspose.finance.ofx.intertransfer/recurringintersyncresponse/
---
## RecurringInterSyncResponse class

Kelas respons sinkronisasi transaksi antarbank berulang.

```csharp
public class RecurringInterSyncResponse : AbstractSyncResponse
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [RecurringInterSyncResponse](recurringintersyncresponse)() | Menginisialisasi instance baru dari kelas [`RecurringInterSyncResponse`](../recurringintersyncresponse). |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.intertransfer/recurringintersyncresponse/accountfrom) { get; set; } | Mendapatkan atau mengatur sumber dari [`BankAccount`](../../aspose.finance.ofx/bankaccount) atau [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) atau [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ya jika token dalam permintaan sinkronisasi lebih lama daripada entri pertama dalam tabel riwayat server. Dalam kasus ini, beberapa respons telah hilang. Tidak jika token dalam permintaan sinkronisasi lebih baru atau cocok dengan token dalam tabel riwayat server. |
| [OfxExtension](../../aspose.finance.ofx.intertransfer/recurringintersyncresponse/ofxextension) { get; set; } | Mendapatkan atau mengatur [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [RecurringInterTransactionResponses](../../aspose.finance.ofx.intertransfer/recurringintersyncresponse/recurringintertransactionresponses) { get; set; } | Mendapatkan atau mengatur koleksi [`RecurringInterTransactionResponse`](../recurringintertransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Mendapatkan atau mengatur token sinkronisasi baru. |

### Lihat Juga

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.InterTransfer](../../aspose.finance.ofx.intertransfer)
* assembly [Aspose.Finance](../../)

<!-- JANGAN EDIT: dihasilkan oleh xmldocmd untuk Aspose.Finance.dll -->
