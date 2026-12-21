---
title: "HTMLInputElement"
second_title: "Aspose.Finance untuk .NET Referensi API"
description: "Kelas ini mewakili kontrol formulir. Tergantung pada lingkungan tempat halaman dilihat, properti value mungkin hanya-baca untuk tipe input unggah file. Untuk tipe input kata sandi, nilai sebenarnya yang dikembalikan mungkin disamarkan untuk mencegah penggunaan tidak sah. Lihat definisi elemen INPUT dalam HTML 4.01."
type: docs
weight: 6980
url: /id/net/aspose.finance.xbrl.dom.html/htmlinputelement/
---
## HTMLInputElement class

Kelas ini mewakili kontrol formulir. Tergantung pada lingkungan tempat halaman dilihat, properti value mungkin hanya-baca untuk tipe input unggah file. Untuk tipe input "password", nilai sebenarnya yang dikembalikan mungkin disamarkan untuk mencegah penggunaan tidak sah. Lihat definisi elemen INPUT dalam HTML 4.01.

```csharp
public class HTMLInputElement : HTMLElement
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Attributes](../../aspose.finance.xbrl.dom/element/attributes) { get; } | Mendapatkan atribut elemen. |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Mendapatkan URI dasar absolut dari node ini atau null jika implementasi tidak dapat memperoleh URI absolut. |
| [ChildElements](../../aspose.finance.xbrl.dom/element/childelements) { get; } | Mendapatkan elemen anak dari elemen. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Mendapatkan node anak. |
| [ClassName](../../aspose.finance.xbrl.dom.html/htmlelement/classname) { get; set; } | Mendapatkan atau mengatur atribut class dari elemen. Atribut ini telah diubah namanya karena konflik dengan kata kunci \"class\" yang muncul di banyak bahasa. Lihat definisi atribut class di HTML 4.01. |
| [Dir](../../aspose.finance.xbrl.dom.html/htmlelement/dir) { get; set; } | Mendapatkan atau mengatur arah dasar teks netral secara arah dan arah tabel. Lihat definisi atribut dir di HTML 4.01. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Mendapatkan anak pertama dari node ini. Jika tidak ada node tersebut, ini mengembalikan null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Mendapatkan apakah node ini memiliki anak. |
| [Id](../../aspose.finance.xbrl.dom.html/htmlelement/id) { get; set; } | Mendapatkan atau mengatur pengidentifikasi elemen. Lihat definisi atribut id di HTML 4.01. |
| [Lang](../../aspose.finance.xbrl.dom.html/htmlelement/lang) { get; set; } | Mendapatkan atau mengatur kode bahasa yang didefinisikan dalam RFC 1766. Lihat definisi atribut lang di HTML 4.01. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Mendapatkan anak terakhir dari node ini. Jika tidak ada node tersebut, ini mengembalikan null. |
| override [LocalName](../../aspose.finance.xbrl.dom/element/localname) { get; } | Mendapatkan nama lokal elemen. |
| override [NamespaceURI](../../aspose.finance.xbrl.dom/element/namespaceuri) { get; } | Mendapatkan URI namespace elemen. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Mendapatkan node yang segera mengikuti node ini. Jika tidak ada node tersebut, ini mengembalikan null. |
| override [NodeName](../../aspose.finance.xbrl.dom/element/nodename) { get; } | Mendapatkan nama node elemen. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Mendapatkan tipe node. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Mendapatkan atau mengatur nilai node ini, tergantung pada tipenya. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Mendapatkan objek dokumen yang terkait dengan node ini. |
| [ParentElement](../../aspose.finance.xbrl.dom/element/parentelement) { get; } | Mendapatkan elemen induk dari elemen. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Mendapatkan node induk. |
| override [Prefix](../../aspose.finance.xbrl.dom/element/prefix) { get; } | Mendapatkan prefiks elemen. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Mendapatkan node yang langsung mendahului node ini. Jika tidak ada node semacam itu, ini mengembalikan null. |
| override [TextContent](../../aspose.finance.xbrl.dom/element/textcontent) { get; set; } | Mendapatkan konten teks dari elemen. |
| [Title](../../aspose.finance.xbrl.dom.html/htmlelement/title) { get; set; } | Mendapatkan atau mengatur judul saran elemen. Lihat definisi atribut title di HTML 4.01. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | Menambahkan node newChild ke akhir daftar anak node ini. |
| [GetAttribute](../../aspose.finance.xbrl.dom/element/getattribute)(string) | Mendapatkan nilai atribut berdasarkan nama. |
| [GetAttributeNS](../../aspose.finance.xbrl.dom/element/getattributens)(string, string) | Mendapatkan nilai atribut berdasarkan nama lokal dan namespace URI. |
| [HasAttribute](../../aspose.finance.xbrl.dom/element/hasattribute)(string) | Mengembalikan true ketika atribut dengan nama tertentu ditentukan pada elemen ini atau memiliki nilai default, false sebaliknya. |
| [HasAttributeNS](../../aspose.finance.xbrl.dom/element/hasattributens)(string, string) | Mengembalikan true ketika atribut dengan nama lokal dan namespace URI tertentu ditentukan pada elemen ini atau memiliki nilai default, false sebaliknya. |
| [RemoveAttribute](../../aspose.finance.xbrl.dom/element/removeattribute)(string) | Menghapus atribut berdasarkan nama. |
| [RemoveAttributeNS](../../aspose.finance.xbrl.dom/element/removeattributens)(string, string) | Menghapus atribut berdasarkan nama lokal dan namespace URI. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Menghapus node anak yang ditunjukkan oleh old child dari daftar anak. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Mengganti node anak old child dengan new child dalam daftar anak, dan mengembalikan node anak lama. |
| [SetAttribute](../../aspose.finance.xbrl.dom/element/setattribute)(string, string) | Menambahkan atribut baru. Jika sebuah atribut dengan nama itu sudah ada di elemen, nilainya diubah menjadi nilai parameter value. |
| [SetAttributeNS](../../aspose.finance.xbrl.dom/element/setattributens)(string, string, string) | Menambahkan atribut baru. Jika sebuah atribut dengan nama lokal dan namespace URI yang sama sudah ada pada elemen, prefiksnya diubah menjadi bagian prefiks dari qualifiedName, dan nilainya diubah menjadi nilai parameter value. |

### Lihat Juga

* class [HTMLElement](../htmlelement)
* namespace [Aspose.Finance.Xbrl.Dom.Html](../../aspose.finance.xbrl.dom.html)
* assembly [Aspose.Finance](../../)

<!-- JANGAN EDIT: dihasilkan oleh xmldocmd untuk Aspose.Finance.dll -->
