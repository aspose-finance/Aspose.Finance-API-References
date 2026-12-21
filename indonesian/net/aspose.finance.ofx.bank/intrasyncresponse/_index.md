---
title: "IntraSyncResponse"
second_title: "Aspose.Finance untuk .NET Referensi API"
description: "Kelas respons sinkronisasi transaksi intrabank."
type: docs
weight: 500
url: /id/net/aspose.finance.ofx.bank/intrasyncresponse/
---
## IntraSyncResponse class

Kelas respons sinkronisasi transaksi intrabank.

```csharp
public class IntraSyncResponse : AbstractSyncResponse
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [IntraSyncResponse](intrasyncresponse)() | Menginisialisasi sebuah instance baru dari kelas [`IntraSyncResponse`](../intrasyncresponse). |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [AccountFrom](../../aspose.finance.ofx.bank/intrasyncresponse/accountfrom) { get; set; } | Mendapatkan atau mengatur sumber dari [`BankAccount`](../../aspose.finance.ofx/bankaccount) atau [`CreditCardAccount`](../../aspose.finance.ofx/creditcardaccount) atau [`LoanAccount`](../../aspose.finance.ofx/loanaccount). |
| [IntraTransactionResponses](../../aspose.finance.ofx.bank/intrasyncresponse/intratransactionresponses) { get; set; } | Mendapatkan atau mengatur koleksi [`IntraTransactionResponse`](../intratransactionresponse). |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ya jika token dalam permintaan sinkronisasi lebih lama daripada entri pertama dalam tabel riwayat server. Dalam kasus ini, beberapa respons telah hilang. Tidak jika token dalam permintaan sinkronisasi lebih baru atau cocok dengan token dalam tabel riwayat server. |
| [OfxExtension](../../aspose.finance.ofx.bank/intrasyncresponse/ofxextension) { get; set; } | Mendapatkan atau mengatur [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Mendapatkan atau mengatur token sinkronisasi baru. |

### Lihat Juga

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Bank](../../aspose.finance.ofx.bank)
* assembly [Aspose.Finance](../../)

<!-- JANGAN EDIT: dihasilkan oleh xmldocmd untuk Aspose.Finance.dll -->
