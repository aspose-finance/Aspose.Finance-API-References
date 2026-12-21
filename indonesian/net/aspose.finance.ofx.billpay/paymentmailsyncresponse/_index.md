---
title: "PaymentMailSyncResponse"
second_title: "Aspose.Finance untuk .NET Referensi API"
description: "Kelas respons sinkronisasi surat pembayaran."
type: docs
weight: 1150
url: /id/net/aspose.finance.ofx.billpay/paymentmailsyncresponse/
---
## PaymentMailSyncResponse class

Kelas respons sinkronisasi surat pembayaran.

```csharp
public class PaymentMailSyncResponse : AbstractSyncResponse
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [PaymentMailSyncResponse](paymentmailsyncresponse)() | Menginisialisasi sebuah instance baru dari kelas [`PaymentMailSyncResponse`](../paymentmailsyncresponse). |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ya jika token dalam permintaan sinkronisasi lebih lama daripada entri pertama dalam tabel riwayat server. Dalam kasus ini, beberapa respons telah hilang. Tidak jika token dalam permintaan sinkronisasi lebih baru atau cocok dengan token dalam tabel riwayat server. |
| [OfxExtension](../../aspose.finance.ofx.billpay/paymentmailsyncresponse/ofxextension) { get; set; } | Mendapatkan atau mengatur [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [PaymentMailTransactionResponses](../../aspose.finance.ofx.billpay/paymentmailsyncresponse/paymentmailtransactionresponses) { get; set; } | Mendapatkan atau mengatur koleksi [`PaymentMailTransactionResponse`](../paymentmailtransactionresponse). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Mendapatkan atau mengatur token sinkronisasi baru. |

### Lihat Juga

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.BillPay](../../aspose.finance.ofx.billpay)
* assembly [Aspose.Finance](../../)

<!-- JANGAN EDIT: dihasilkan oleh xmldocmd untuk Aspose.Finance.dll -->
