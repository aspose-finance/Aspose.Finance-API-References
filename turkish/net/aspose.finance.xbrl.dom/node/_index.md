---
title: "Node"
second_title: "Aspose.Finance .NET için API Referansı"
description: "Node sınıfı, tüm Document nesne modelinin temel veri tipidir. Belge ağacında tek bir düğümü temsil eder."
type: docs
weight: 7460
url: /tr/net/aspose.finance.xbrl.dom/node/
---
## Node class

Node sınıfı, tüm Document nesne modelinin temel veri tipidir. Belge ağacında tek bir düğümü temsil eder.

```csharp
public abstract class Node
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Bu düğümün mutlak temel URI'sını alır; uygulama mutlak bir URI elde edemezse null döner. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Alt düğümleri alır. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Bu düğümün ilk çocuğunu alır. Böyle bir düğüm yoksa null döner. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Bu düğümün herhangi bir çocuğu olup olmadığını alır. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Bu düğümün son çocuğunu alır. Böyle bir düğüm yoksa null döner. |
| virtual [LocalName](../../aspose.finance.xbrl.dom/node/localname) { get; } | Bu düğümün nitelikli adının yerel kısmını alır. |
| virtual [NamespaceURI](../../aspose.finance.xbrl.dom/node/namespaceuri) { get; } | Bu düğümün ad alanı URI'sını alır. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Bu düğümü hemen izleyen düğümü alır. Böyle bir düğüm yoksa null döner. |
| abstract [NodeName](../../aspose.finance.xbrl.dom/node/nodename) { get; } | Düğümün adını, tipine bağlı olarak alır. |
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

## Alanlar

| Ad | Açıklama |
| --- | --- |
| const [COMMENT_NODE](../../aspose.finance.xbrl.dom/node/comment_node) | Yorum düğüm tipi. |
| const [DOCUMENT_NODE](../../aspose.finance.xbrl.dom/node/document_node) | Belge düğüm tipi. |
| const [DOCUMENT_TYPE_NODE](../../aspose.finance.xbrl.dom/node/document_type_node) | Belge tipi düğüm tipi. |
| const [ELEMENT_NODE](../../aspose.finance.xbrl.dom/node/element_node) | Eleman düğüm tipi. |
| const [PROCESSING_INSTRUCTION_NODE](../../aspose.finance.xbrl.dom/node/processing_instruction_node) | İşleme talimatı düğüm tipi. |
| const [TEXT_NODE](../../aspose.finance.xbrl.dom/node/text_node) | Metin düğüm tipi. |

### Ayrıca Bakınız

* namespace [Aspose.Finance.Xbrl.Dom](../../aspose.finance.xbrl.dom)
* assembly [Aspose.Finance](../../)

<!-- DÜZENLEMEYİN: xmldocmd tarafından oluşturuldu Aspose.Finance.dll için -->
