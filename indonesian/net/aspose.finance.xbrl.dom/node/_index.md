---
title: "Node"
second_title: "Aspose.Finance untuk .NET Referensi API"
description: "Kelas Node adalah tipe data utama untuk seluruh Model Objek Dokumen. Ini mewakili satu node dalam pohon dokumen."
type: docs
weight: 7460
url: /id/net/aspose.finance.xbrl.dom/node/
---
## Node class

Kelas Node adalah tipe data utama untuk seluruh Model Objek Dokumen. Ini mewakili satu node dalam pohon dokumen.

```csharp
public abstract class Node
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Mendapatkan URI dasar absolut dari node ini atau null jika implementasi tidak dapat memperoleh URI absolut. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Mendapatkan node anak. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Mendapatkan anak pertama dari node ini. Jika tidak ada node tersebut, ini mengembalikan null. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Mendapatkan apakah node ini memiliki anak. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Mendapatkan anak terakhir dari node ini. Jika tidak ada node tersebut, ini mengembalikan null. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Mendapatkan bagian lokal dari nama yang memenuhi syarat node ini. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Mendapatkan URI ruang nama dari node ini. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Mendapatkan node yang segera mengikuti node ini. Jika tidak ada node tersebut, ini mengembalikan null. |
| abstract [NodeName](../../aspose.finance.xbrl.dom/node/nodename) { get; } | Mendapatkan nama node, tergantung pada tipenya. |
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
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | Menghapus node anak yang ditunjukkan oleh old child dari daftar anak. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Mengganti node anak old child dengan new child dalam daftar anak, dan mengembalikan node anak lama. |

## Fields

| Nama | Deskripsi |
| --- | --- |
| const [COMMENT_NODE](../../aspose.finance.xbrl.dom/node/comment_node) | Tipe node komentar. |
| const [DOCUMENT_NODE](../../aspose.finance.xbrl.dom/node/document_node) | Tipe node dokumen. |
| const [DOCUMENT_TYPE_NODE](../../aspose.finance.xbrl.dom/node/document_type_node) | Tipe node tipe dokumen. |
| const [ELEMENT_NODE](../../aspose.finance.xbrl.dom/node/element_node) | Tipe node elemen. |
| const [PROCESSING_INSTRUCTION_NODE](../../aspose.finance.xbrl.dom/node/processing_instruction_node) | Tipe node instruksi pemrosesan. |
| const [TEXT_NODE](../../aspose.finance.xbrl.dom/node/text_node) | Tipe node teks. |

### Lihat Juga

* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- JANGAN EDIT: dihasilkan oleh xmldocmd untuk Aspose.Finance.dll -->
