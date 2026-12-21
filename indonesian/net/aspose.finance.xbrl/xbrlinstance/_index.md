---
title: "XbrlInstance"
second_title: "Aspose.Finance untuk .NET Referensi API"
description: "Instansi XBRL adalah fragmen XML dengan elemen akar yang memiliki tag xbrl. Instansi XBRL berisi fakta laporan bisnis dengan setiap fakta yang sesuai dengan Concept./concept yang didefinisikan dalam DTS pendukung mereka. Instansi XBRL juga berisi konteks dan unit yang menyediakan informasi tambahan yang diperlukan untuk menafsirkan fakta dalam instansi."
type: docs
weight: 8250
url: /id/net/aspose.finance.xbrl/xbrlinstance/
---
## XbrlInstance class

Instansi XBRL adalah fragmen XML dengan elemen akar yang memiliki tag xbrl. Instansi XBRL berisi fakta laporan bisnis, dengan setiap fakta yang sesuai dengan [`Concept`](../concept) yang didefinisikan dalam DTS pendukung mereka. Instansi XBRL juga berisi konteks dan unit yang menyediakan informasi tambahan yang diperlukan untuk menafsirkan fakta dalam instansi.

```csharp
public class XbrlInstance
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| [ArcroleReferences](../../aspose.finance.xbrl/xbrlinstance/arcrolereferences) { get; set; } | Mendapatkan atau mengatur koleksi objek [`ArcroleReference`](../arcrolereference) dalam instansi XBRL. |
| [Contexts](../../aspose.finance.xbrl/xbrlinstance/contexts) { get; set; } | Mendapatkan atau mengatur koleksi objek [`Context`](../context) dalam instansi XBRL. |
| [Facts](../../aspose.finance.xbrl/xbrlinstance/facts) { get; } | Mendapatkan koleksi objek [`Fact`](../fact) dalam instansi XBRL. |
| [FootnoteLinks](../../aspose.finance.xbrl/xbrlinstance/footnotelinks) { get; set; } | Mendapatkan atau mengatur koleksi objek [`FootnoteLink`](../footnotelink) dalam instansi XBRL. |
| [Items](../../aspose.finance.xbrl/xbrlinstance/items) { get; } | Mendapatkan koleksi objek [`Item`](../item) dalam instansi XBRL. |
| [LinkbaseRefCollection](../../aspose.finance.xbrl/xbrlinstance/linkbaserefcollection) { get; } | Mendapatkan [`LinkbaseRefCollection`](./linkbaserefcollection) dalam [`XbrlInstance`](../xbrlinstance). |
| [RoleReferences](../../aspose.finance.xbrl/xbrlinstance/rolereferences) { get; set; } | Mendapatkan atau mengatur koleksi objek [`RoleReference`](../rolereference) dalam instance XBRL. |
| [SchemaLocation](../../aspose.finance.xbrl/xbrlinstance/schemalocation) { get; set; } | Mendapatkan atau mengatur lokasi skema |
| [SchemaRefs](../../aspose.finance.xbrl/xbrlinstance/schemarefs) { get; } | Mendapatkan koleksi SchemaRef. |
| [Units](../../aspose.finance.xbrl/xbrlinstance/units) { get; set; } | Mendapatkan atau mengatur koleksi objek [`Unit`](../unit) dalam instance XBRL. |
| [ValidationErrors](../../aspose.finance.xbrl/xbrlinstance/validationerrors) { get; } | Mendapatkan koleksi kesalahan validasi. |
| [XbrlDocument](../../aspose.finance.xbrl/xbrlinstance/xbrldocument) { get; } | Dapatkan [`XbrlDocument`](./xbrldocument) yang berisi instance ini. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [CreateElement](../../aspose.finance.xbrl/xbrlinstance/createelement)(string, string, string) | Buat elemen baru. |
| [GetAllLinkbaseRefCollections](../../aspose.finance.xbrl/xbrlinstance/getalllinkbaserefcollections)() | Dapatkan semua koleksi referensi linkbase dalam instance xbrl dan referensi skema. |
| [GetArcroleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getarcroletypebyuri)(string) | Mendapatkan ArcroleType yang memiliki uri yang ditentukan. |
| [GetConceptById](../../aspose.finance.xbrl/xbrlinstance/getconceptbyid)(string) | Mendapatkan konsep yang memiliki id yang ditentukan. |
| [GetConceptByLoc](../../aspose.finance.xbrl/xbrlinstance/getconceptbyloc)(Loc) | Mendapatkan konsep berdasarkan penentu. |
| [GetConceptByName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyname)(string) | Mendapatkan konsep yang memiliki nama yang ditentukan. |
| [GetConceptByUriAndName](../../aspose.finance.xbrl/xbrlinstance/getconceptbyuriandname)(string, string) | Mendapatkan konsep yang memiliki uri dan nama yang ditentukan. |
| [GetContextById](../../aspose.finance.xbrl/xbrlinstance/getcontextbyid)(string) | Mendapatkan konteks yang memiliki id yang ditentukan. |
| [GetPresentationLinks](../../aspose.finance.xbrl/xbrlinstance/getpresentationlinks)(string, string) | Mendapatkan tautan presentasi dalam instance xbrl. |
| [GetRoleTypeByURI](../../aspose.finance.xbrl/xbrlinstance/getroletypebyuri)(string) | Mendapatkan RoleType yang memiliki uri yang ditentukan. |
| [GetUnitById](../../aspose.finance.xbrl/xbrlinstance/getunitbyid)(string) | Mendapatkan unit yang memiliki id yang ditentukan. |
| [IsValid](../../aspose.finance.xbrl/xbrlinstance/isvalid)() | Memeriksa apakah instance XBRL ini valid. |
| [Validate](../../aspose.finance.xbrl/xbrlinstance/validate)() | Memvalidasi instance XBRL ini. |

### Lihat Juga

* namespace [Aspose.Finance.Xbrl](../../aspose.finance.xbrl)
* assembly [Aspose.Finance](../../)

<!-- JANGAN EDIT: dihasilkan oleh xmldocmd untuk Aspose.Finance.dll -->
