---
title: "BillPayMessageSetV1"
second_title: "Aspose.Finance untuk .NET Referensi API"
description: "Versi 1 dari set pesan pembayaran tagihan."
type: docs
weight: 4420
url: /id/net/aspose.finance.ofx.profile/billpaymessagesetv1/
---
## BillPayMessageSetV1 class

Versi 1 dari set pesan pembayaran tagihan.

```csharp
public class BillPayMessageSetV1 : AbstractMessageSetVersion
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [BillPayMessageSetV1](billpaymessagesetv1)() | Menginisialisasi instance baru dari kelas [`BillPayMessageSetV1`](../billpaymessagesetv1). |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [BillPresentmentContext](../../aspose.finance.ofx.profile/billpaymessagesetv1/billpresentmentcontext) { get; set; } | Mendapatkan atau mengatur apakah penyedia pembayaran mendukung informasi konteks penyajian tagihan dalam operasi pembayaran. |
| [CanAddPayee](../../aspose.finance.ofx.profile/billpaymessagesetv1/canaddpayee) { get; set; } | Mendapatkan atau mengatur apakah pengguna dapat menambahkan penerima pembayaran. Jika false, pengguna dibatasi pada penerima pembayaran yang ditambahkan ke daftar penerima pengguna oleh sistem pembayaran. |
| [CanModificationModels](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationmodels) { get; set; } | Mendapatkan atau mengatur apakah mengizinkan modifikasi pada model. |
| [CanModificationPayments](../../aspose.finance.ofx.profile/billpaymessagesetv1/canmodificationpayments) { get; set; } | Mendapatkan atau mengatur apakah mengizinkan modifikasi pada pembayaran. |
| [DaysWithdrawal](../../aspose.finance.ofx.profile/billpaymessagesetv1/dayswithdrawal) { get; set; } | Mendapatkan atau mengatur offset ke tanggal penarikan. |
| [DefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/defaultdaystopay) { get; set; } | Mendapatkan atau mengatur jumlah hari default untuk membayar dengan cek (kecuali dengan transfer). |
| [DifferentFirstPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentfirstpayment) { get; set; } | Mendapatkan atau mengatur apakah mendukung penentuan jumlah yang berbeda untuk pembayaran pertama yang dihasilkan oleh model |
| [DifferentLastPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/differentlastpayment) { get; set; } | Mendapatkan atau mengatur apakah mendukung penentuan jumlah yang berbeda untuk pembayaran terakhir yang dihasilkan oleh model |
| [HasExtendedPayment](../../aspose.finance.ofx.profile/billpaymessagesetv1/hasextendedpayment) { get; set; } | Mendapatkan atau mengatur apakah mendukung pembayaran bisnis !:ExtendedPayment. |
| [MessageSetCore](../../aspose.finance.ofx.profile/abstractmessagesetversion/messagesetcore) { get; set; } | Mendapatkan atau mengatur [`MessageSetCore`](../abstractmessagesetversion/messagesetcore). |
| [ModelWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/modelwindow) { get; set; } | Mendapatkan atau mengatur jendela model; jumlah hari sebelum transaksi berulang dijadwalkan untuk diproses sehingga diinstansiasi pada sistem. |
| [PaymentByAddress](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbyaddress) { get; set; } | Mendapatkan atau mengatur apakah mendukung pembayaran kepada penerima yang diidentifikasi melalui alamat penagihan, yaitu, [`Payee`](../../aspose.finance.ofx/payee). |
| [PaymentByPayeeId](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbypayeeid) { get; set; } | Mendapatkan atau mengatur apakah mendukung pembayaran kepada penerima yang diidentifikasi melalui ID penerima yang disediakan server. |
| [PaymentByTransfer](../../aspose.finance.ofx.profile/billpaymessagesetv1/paymentbytransfer) { get; set; } | Mendapatkan atau mengatur apakah pembayaran kepada penerima yang diidentifikasi melalui akun tujuan |
| [PostProcessWindow](../../aspose.finance.ofx.profile/billpaymessagesetv1/postprocesswindow) { get; set; } | Mendapatkan atau mengatur jumlah hari setelah transaksi diproses sehingga dapat diakses untuk permintaan status. |
| [ProcessingDaysOffs](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingdaysoffs) { get; set; } | Mendapatkan atau mengatur hari dalam seminggu ketika tidak ada pemrosesan. |
| [ProcessingEndTime](../../aspose.finance.ofx.profile/billpaymessagesetv1/processingendtime) { get; set; } | Mendapatkan atau mengatur waktu pada hari tersebut ketika pemrosesan berakhir. |
| [StatusViaMods](../../aspose.finance.ofx.profile/billpaymessagesetv1/statusviamods) { get; set; } | Jika true, server mendukung komunikasi perubahan status pembayaran yang diinisiasi server melalui pesan !:PaymentModResponse. |
| [TransferDaysWithdraw](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdayswithdraw) { get; set; } | Mendapatkan atau mengatur jumlah hari sebelum tanggal pemrosesan ketika dana ditarik untuk pembayaran melalui transfer. |
| [TransferDefaultDaysToPay](../../aspose.finance.ofx.profile/billpaymessagesetv1/transferdefaultdaystopay) { get; set; } | Mendapatkan atau mengatur jumlah hari default untuk membayar melalui transfer. |

### Lihat Juga

* class [AbstractMessageSetVersion](../abstractmessagesetversion)
* namespace [Aspose.Finance.Ofx.Profile](../../aspose.finance.ofx.profile)
* assembly [Aspose.Finance](../../)

<!-- JANGAN EDIT: dihasilkan oleh xmldocmd untuk Aspose.Finance.dll -->
