---
title: "PayeeSyncResponse"
second_title: "Aspose.Finance untuk .NET Referensi API"
description: "Kelas respons sinkronisasi daftar penerima pembayaran."
type: docs
weight: 1020
url: /id/net/aspose.finance.ofx.billpay/payeesyncresponse/
---
## PayeeSyncResponse class

Kelas respons sinkronisasi daftar penerima pembayaran.

```csharp
public class PayeeSyncResponse : AbstractSyncResponse
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [PayeeSyncResponse](payeesyncresponse)() | Menginisialisasi instance baru dari kelas [`PayeeSyncResponse`](../payeesyncresponse). |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ya jika token dalam permintaan sinkronisasi lebih lama daripada entri pertama dalam tabel riwayat server. Dalam kasus ini, beberapa respons telah hilang. Tidak jika token dalam permintaan sinkronisasi lebih baru atau cocok dengan token dalam tabel riwayat server. |
| [OfxExtension](../../aspose.finance.ofx.billpay/payeesyncresponse/ofxextension) { get; set; } | Mendapatkan atau mengatur [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [PayeeTransactionResponses](../../aspose.finance.ofx.billpay/payeesyncresponse/payeetransactionresponses) { get; set; } | Mendapatkan atau mengatur koleksi [`PayeeTransactionResponse`](../payeetransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Mendapatkan atau mengatur token sinkronisasi baru. |

### Lihat Juga

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- JANGAN EDIT: dihasilkan oleh xmldocmd untuk Aspose.Finance.dll -->
