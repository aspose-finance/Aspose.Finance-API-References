---
title: "BillPaymentStatusCodeEnum"
second_title: "Aspose.Finance untuk .NET Referensi API"
description: "Enum kode status pembayaran tagihan."
type: docs
weight: 1440
url: /id/net/aspose.finance.ofx.billerdelivery/billpaymentstatuscodeenum/
---
## BillPaymentStatusCodeEnum enumeration

Enum kode status pembayaran tagihan.

```csharp
public enum BillPaymentStatusCodeEnum
```

### Nilai

| Nama | Nilai | Deskripsi |
| --- | --- | --- |
| PAIDOUTOFBAND | `0` | Pembayaran telah dimulai untuk tagihan ini melalui mekanisme yang tidak melaporkan status melalui OFX. Status ini dimaksudkan untuk menunjukkan bahwa pelanggan telah membayar penagih secara langsung dengan uang tunai atau cek atau telah memulai pembayaran elektronik melalui mekanisme yang tidak melaporkan status pembayaran melalui OFX. |
| AUTOPAY | `1` | Penagih atau Penyedia Layanan akan memulai pembayaran berdasarkan pra-otorisasi oleh pelanggan, biasanya instruksi “berlaku sampai dibatalkan” tanpa tanggal akhir yang ditentukan. Di AS hal ini sering diimplementasikan menggunakan debit ACH pra-otorisasi yang berulang, meskipun beberapa Penagih menawarkan pembayaran otomatis pra-otorisasi melalui kartu kredit. Contohnya termasuk pemotongan bulanan untuk membayar hipotek, pembayaran reguler dari rekening giro ke kartu kredit, dan Layanan Pembayaran Otomatis (APS) yang ditawarkan oleh banyak utilitas. Seperti NONE, ini mungkin merupakan status pembayaran awal tagihan. |
| CANCELLED | `2` | Pelanggan membatalkan pembayaran yang sebelumnya dijadwalkan. |
| UNPAYABLE | `3` | Tidak ada Instrumen Pembayaran yang diizinkan untuk tagihan ini yang didukung oleh Penyedia Pembayaran. Ini dimaksudkan untuk digunakan ketika tagihan membatasi pembayaran ke subset Instrumen Pembayaran yang diizinkan dalam entri Direktori Penagih. Hal ini dapat terjadi jika Penyedia Pembayaran atau Penagih mengubah jenis instrumen pembayaran yang didukung setelah pendaftaran dan aktivasi akun. |
| NONE | `4` | Tidak ada pembayaran yang dijadwalkan, maupun yang telah dilakukan terhadap tagihan ini. Ini mungkin merupakan status pembayaran awal sebuah tagihan. |
| SCHEDULED | `5` | Pembayaran telah dijadwalkan, tetapi belum diproses terhadap tagihan ini. |
| PROCESSED | `6` | Pembayaran telah diproses terhadap tagihan ini, dan tidak dapat lagi dibatalkan. |
| POSTED | `7` | Penagih telah mencatat pembayaran terhadap tagihan ini. |

### Lihat Juga

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- JANGAN EDIT: dihasilkan oleh xmldocmd untuk Aspose.Finance.dll -->
