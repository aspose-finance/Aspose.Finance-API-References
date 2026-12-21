---
title: "ProcessingInstruction"
second_title: "Aspose.Finance untuk .NET Referensi API"
description: "Kelas ini mewakili instruksi pemrosesan yang digunakan dalam XML sebagai cara untuk menyimpan informasi spesifik prosesor dalam teks dokumen."
type: docs
weight: 7480
url: /id/net/aspose.finance.xbrl.dom/processinginstruction/
---
## ProcessingInstruction class

Kelas ini mewakili "processing instruction", yang digunakan dalam XML sebagai cara untuk menyimpan informasi spesifik prosesor dalam teks dokumen.

```csharp
public class ProcessingInstruction : CharacterData
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Mendapatkan URI dasar absolut dari node ini atau null jika implementasi tidak dapat memperoleh URI absolut. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Mendapatkan node anak. |
| [Data](../../aspose.finance.xbrl.dom/characterdata/data) { get; set; } | Mendapatkan atau mengatur data karakter dari node yang mengimplementasikan antarmuka ini. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Mendapatkan anak pertama dari node ini. Jika tidak ada node tersebut, ini mengembalikan null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Mendapatkan apakah node ini memiliki anak. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Mendapatkan anak terakhir dari node ini. Jika tidak ada node tersebut, ini mengembalikan null. |
| [Length](../../aspose.finance.xbrl.dom/characterdata/length) { get; } | Mendapatkan jumlah unit 16-bit yang tersedia melalui data. Nilai ini dapat menjadi nol, yaitu node CharacterData mungkin kosong. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Mendapatkan bagian lokal dari nama yang memenuhi syarat node ini. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Mendapatkan URI ruang nama dari node ini. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Mendapatkan node yang segera mengikuti node ini. Jika tidak ada node tersebut, ini mengembalikan null. |
| override [NodeName](../../aspose.finance.xbrl.dom/processinginstruction/nodename) { get; } | Mendapatkan nama instruksi pemrosesan ini. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Mendapatkan tipe node. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Mendapatkan atau mengatur nilai node ini, tergantung pada tipenya. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Mendapatkan objek dokumen yang terkait dengan node ini. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Mendapatkan node induk. |
| virtual [Prefix](../../aspose.finance.xbrl.dom/node/prefix) { get; set; } | Mendapatkan atau mengatur awalan ruang nama dari node ini. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Mendapatkan node yang langsung mendahului node ini. Jika tidak ada node semacam itu, ini mengembalikan null. |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | Mendapatkan atau mengatur konten teks dari node ini dan turunannya. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Menambahkan node newChild ke akhir daftar anak node ini. |
| virtual [AppendData](../../aspose.finance.xbrl.dom/characterdata/appenddata)(string) | Menambahkan string ke akhir data karakter node. |
| virtual [DeleteData](../../aspose.finance.xbrl.dom/characterdata/deletedata)(int, int) | Menghapus rentang konten dari node. |
| virtual [InsertData](../../aspose.finance.xbrl.dom/characterdata/insertdata)(int, string) | Menyisipkan string pada offset yang ditentukan. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Menghapus node anak yang ditunjukkan oleh old child dari daftar anak. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Mengganti node anak old child dengan new child dalam daftar anak, dan mengembalikan node anak lama. |
| virtual [ReplaceData](../../aspose.finance.xbrl.dom/characterdata/replacedata)(int, int, string) | Mengganti karakter yang dimulai pada offset yang ditentukan dengan string yang ditentukan. |
| virtual [Substring](../../aspose.finance.xbrl.dom/characterdata/substring)(int, int) | Mengekstrak rentang data dari node. |

### Lihat Juga

* class [CharacterData](../characterdata)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- JANGAN EDIT: dihasilkan oleh xmldocmd untuk Aspose.Finance.dll -->
