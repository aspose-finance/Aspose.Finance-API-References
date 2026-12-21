---
title: "ProcessingInstruction"
second_title: "Aspose.Finance .NET için API Referansı"
description: "Bu sınıf, XML'de işlemciye özgü bilgileri belgenin metninde tutmak için kullanılan bir işleme talimatını temsil eder."
type: docs
weight: 7480
url: /tr/net/aspose.finance.xbrl.dom/processinginstruction/
---
## ProcessingInstruction class

Sınıf, belge metninde işlemciye özgü bilgileri tutmak için XML'de kullanılan "işlem talimatı"nı temsil eder.

```csharp
public class ProcessingInstruction : CharacterData
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Bu düğümün mutlak temel URI'sını alır; uygulama mutlak bir URI elde edemezse null döner. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Alt düğümleri alır. |
| [Data](../../aspose.finance.xbrl.dom/characterdata/data) { get; set; } | Bu arayüzü uygulayan düğümün karakter verisini alır veya ayarlar. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Bu düğümün ilk çocuğunu alır. Böyle bir düğüm yoksa null döner. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Bu düğümün herhangi bir çocuğu olup olmadığını alır. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Bu düğümün son çocuğunu alır. Böyle bir düğüm yoksa null döner. |
| [Length](../../aspose.finance.xbrl.dom/characterdata/length) { get; } | Veri aracılığıyla erişilebilen 16-bit birimlerin sayısını alır. Bu değer sıfır olabilir, yani CharacterData düğümleri boş olabilir. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Bu düğümün nitelikli adının yerel kısmını alır. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Bu düğümün ad alanı URI'sını alır. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Bu düğümü hemen izleyen düğümü alır. Böyle bir düğüm yoksa null döner. |
| override [NodeName](../../aspose.finance.xbrl.dom/processinginstruction/nodename) { get; } | Bu işleme talimatının adını alır. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Düğüm tipini alır. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Bu düğümün değerini, tipine bağlı olarak alır veya ayarlar. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Bu düğümle ilişkili belge nesnesini alır. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Üst düğümü alır. |
| virtual [Prefix](../../aspose.finance.xbrl.dom/node/prefix) { get; set; } | Bu düğümün ad alanı önekini alır veya ayarlar. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Bu düğümden hemen önce gelen düğümü alır. Böyle bir düğüm yoksa, bu null döndürür. |
| virtual [TextContent](../../aspose.finance.xbrl.dom/node/textcontent) { get; set; } | Bu düğümün ve alt düğümlerinin metin içeriğini alır veya ayarlar. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | newChild düğümünü bu düğümün çocuk listesine sonuna ekler. |
| virtual [AppendData](../../aspose.finance.xbrl.dom/characterdata/appenddata)(string) | Düğümün karakter verisinin sonuna dizeyi ekler. |
| virtual [DeleteData](../../aspose.finance.xbrl.dom/characterdata/deletedata)(int, int) | Düğümden bir içerik aralığını kaldırır. |
| virtual [InsertData](../../aspose.finance.xbrl.dom/characterdata/insertdata)(int, string) | Belirtilen konumda bir dize ekler. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | old child tarafından gösterilen çocuk düğümünü çocuk listesinden kaldırır. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Çocuk listesindeki eski çocuk düğümünü (old child) yeni çocuk (new child) ile değiştirir ve eski çocuk düğümünü döndürür. |
| virtual [ReplaceData](../../aspose.finance.xbrl.dom/characterdata/replacedata)(int, int, string) | Belirtilen konumdan başlayan karakterleri belirtilen dizeyle değiştirir. |
| virtual [Substring](../../aspose.finance.xbrl.dom/characterdata/substring)(int, int) | Düğümden bir veri aralığını çıkarır. |

### Ayrıca Bakınız

* class [CharacterData](../characterdata)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- DÜZENLEMEYİN: xmldocmd tarafından oluşturuldu Aspose.Finance.dll için -->
