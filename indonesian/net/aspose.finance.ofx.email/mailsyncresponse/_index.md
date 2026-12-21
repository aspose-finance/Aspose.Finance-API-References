---
title: "MailSyncResponse"
second_title: "Aspose.Finance untuk .NET Referensi API"
description: "Kelas respons sinkronisasi email."
type: docs
weight: 2190
url: /id/net/aspose.finance.ofx.email/mailsyncresponse/
---
## MailSyncResponse class

Kelas respons sinkronisasi email.

```csharp
public class MailSyncResponse : AbstractSyncResponse
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [MailSyncResponse](mailsyncresponse)() | Menginisialisasi sebuah instance baru dari kelas [`MailSyncResponse`](../mailsyncresponse). |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [LostSynchronization](../../aspose.finance.ofx/abstractsyncresponse/lostsynchronization) { get; set; } | Ya jika token dalam permintaan sinkronisasi lebih lama daripada entri pertama dalam tabel riwayat server. Dalam kasus ini, beberapa respons telah hilang. Tidak jika token dalam permintaan sinkronisasi lebih baru atau cocok dengan token dalam tabel riwayat server. |
| [MailTransactionResponses](../../aspose.finance.ofx.email/mailsyncresponse/mailtransactionresponses) { get; set; } | Mendapatkan atau mengatur koleksi [`MailTransactionResponse`](../mailtransactionresponse). |
| [OfxExtension](../../aspose.finance.ofx.email/mailsyncresponse/ofxextension) { get; set; } | Mendapatkan atau mengatur [`OfxExtensionType`](../../aspose.finance.ofx/ofxextensiontype). |
| [Token](../../aspose.finance.ofx/abstractsyncresponse/token) { get; set; } | Mendapatkan atau mengatur token sinkronisasi baru. |

### Lihat Juga

* class [AbstractSyncResponse](../../aspose.finance.ofx/abstractsyncresponse)
* namespace [Aspose.Finance.Ofx.Email](../../aspose.finance.ofx.email)
* assembly [Aspose.Finance](../../)

<!-- JANGAN EDIT: dihasilkan oleh xmldocmd untuk Aspose.Finance.dll -->
