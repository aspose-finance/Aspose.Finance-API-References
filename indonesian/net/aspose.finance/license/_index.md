---
title: "Lisensi"
second_title: "Aspose.Finance untuk .NET Referensi API"
description: "Menyediakan metode untuk melisensikan komponen."
type: docs
weight: 10
url: /id/net/aspose.finance/license/
---
## License class

Menyediakan metode untuk melisensikan komponen.

```csharp
public class License
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [License](license)() | Menginisialisasi instance baru dari kelas ini. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [SetLicense](../../aspose.finance/license/setlicense#setlicense)(Stream) | Memberi lisensi pada komponen. |
| [SetLicense](../../aspose.finance/license/setlicense#setlicense_1)(string) | Memberi lisensi pada komponen. |

### Contoh

Dalam contoh ini, akan dicoba untuk menemukan file lisensi bernama MyLicense.lic di folder yang berisi komponen, di folder yang berisi assembly pemanggil, di folder assembly entri, dan kemudian di sumber daya tersemat dari assembly pemanggil.

```csharp
[C#]

License license = new License();
license.SetLicense("MyLicense.lic");


[Visual Basic]

Dim license As license = New license
License.SetLicense("MyLicense.lic")
```

file jar komponen:

```csharp
License license = new License();
license.setLicense("MyLicense.lic");
```

### Lihat Juga

* namespace [Aspose.Finance](../../aspose.finance)
* assembly [Aspose.Finance](../../)

<!-- JANGAN EDIT: dihasilkan oleh xmldocmd untuk Aspose.Finance.dll -->
