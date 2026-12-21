---
title: "Document"
second_title: "Aspose.Finance .NET için API Referansı"
description: "Bu Document, tüm satır içi xbrl belgesini temsil eder. Kavramsal olarak belge ağacının kökü olup, belgenin verilerine birincil erişimi sağlar."
type: docs
weight: 6690
url: /tr/net/aspose.finance.xbrl.dom/document/
---
## Document class

Document, tüm satır içi xbrl belgesini temsil eder. Kavramsal olarak, belge ağacının kökü olup, belgenin verilerine birincil erişimi sağlar.

```csharp
public class Document : Node
```

## Yapıcılar

| Ad | Açıklama |
| --- | --- |
| [Document](document)() | Varsayılan yapıcı. |

## Özellikler

| Ad | Açıklama |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Bu düğümün mutlak temel URI'sını alır; uygulama mutlak bir URI elde edemezse null döner. |
| [CharacterSet](../../aspose.finance.xbrl.dom/document/characterset) { get; } | Belgenin kodlamasını alır. |
| [ChildElements](../../aspose.finance.xbrl.dom/document/childelements) { get; } | Alt öğeleri alır. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Alt düğümleri alır. |
| [ContentType](../../aspose.finance.xbrl.dom/document/contenttype) { get; } | Belgenin içerik türünü alır. |
| [DocumentElement](../../aspose.finance.xbrl.dom/document/documentelement) { get; } | Bu, belgenin belge öğesi olan alt düğüme doğrudan erişim sağlayan kullanışlı bir özelliktir. |
| [DocumentURI](../../aspose.finance.xbrl.dom/document/documenturi) { get; } | Belgenin URI'sını alır. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Bu düğümün ilk çocuğunu alır. Böyle bir düğüm yoksa null döner. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Bu düğümün herhangi bir çocuğu olup olmadığını alır. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Bu düğümün son çocuğunu alır. Böyle bir düğüm yoksa null döner. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Bu düğümün nitelikli adının yerel kısmını alır. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Bu düğümün ad alanı URI'sını alır. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Bu düğümü hemen izleyen düğümü alır. Böyle bir düğüm yoksa null döner. |
| override [NodeName](../../aspose.finance.xbrl.dom/document/nodename) { get; } | Belgenin düğüm adını alır. |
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
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | old child tarafından gösterilen çocuk düğümünü çocuk listesinden kaldırır. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Çocuk listesindeki eski çocuk düğümünü (old child) yeni çocuk (new child) ile değiştirir ve eski çocuk düğümünü döndürür. |

### Ayrıca Bakınız

* class [Node](../node)
* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- DÜZENLEMEYİN: xmldocmd tarafından oluşturuldu Aspose.Finance.dll için -->
