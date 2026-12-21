---
title: "BillStatusCodeEnum"
second_title: "Aspose.Finance untuk .NET Referensi API"
description: "Enum kode status tagihan."
type: docs
weight: 1470
url: /id/net/aspose.finance.ofx.billerdelivery/billstatuscodeenum/
---
## BillStatusCodeEnum enumeration

Enum kode status tagihan.

```csharp
public enum BillStatusCodeEnum
```

### Nilai

| Nama | Nilai | Deskripsi |
| --- | --- | --- |
| WITHDRAWN | `0` | Penerbit atau pembuat tagihan tidak lagi menginginkan tagihan ini ditampilkan. |
| UNDELIVERABLE | `1` | Upaya untuk mengirimkan tagihan ini kepada konsumen secara tepat waktu telah gagal. Status ini biasanya tidak digunakan saat menyajikan tagihan kepada konsumen. Namun, notifikasi yang menggunakan status ini mencakup banyak kasus yang berguna. |
| NEW | `2` | Server belum mengirimkan tagihan ke klien atau proksi klien. Ini adalah kode status awal sebuah tagihan. |
| DELIVERED | `3` | Server telah mengirimkan tagihan ke klien atau proksi klien. |
| VIEWED | `4` | Pelanggan telah melihat tagihan. Menunjukkan status sebelumnya adalah DELIVERED. |
| RETIRED | `5` | Pelanggan tidak lagi ingin melihat tagihan ini. Menunjukkan status sebelumnya adalah DELIVERED. |

### Lihat Juga

* namespace [Aspose.Finance.Ofx.BillerDelivery](../../aspose.finance.ofx.billerdelivery)
* assembly [Aspose.Finance](../../)

<!-- JANGAN EDIT: dihasilkan oleh xmldocmd untuk Aspose.Finance.dll -->
