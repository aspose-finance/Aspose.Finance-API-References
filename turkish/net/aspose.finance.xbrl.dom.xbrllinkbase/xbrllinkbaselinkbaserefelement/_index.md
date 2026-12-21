---
title: "XbrlLinkbaseLinkbaseRefElement"
second_title: "Aspose.Finance .NET için API Referansı"
description: "Sınıf, xbrl linkbase linkbaseRef öğesini temsil eder."
type: docs
weight: 7590
url: /tr/net/aspose.finance.xbrl.dom.xbrllinkbase/xbrllinkbaselinkbaserefelement/
---
## XbrlLinkbaseLinkbaseRefElement class

Sınıf, xbrl linkbase linkbaseRef öğesini temsil eder.

```csharp
public class XbrlLinkbaseLinkbaseRefElement : XbrlLinkbaseElement
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Attributes](../../aspose.finance.xbrl.dom/element/attributes) { get; } | Elemanın özniteliklerini alır. |
| virtual [BaseURI](../../aspose.finance.xbrl.dom/node/baseuri) { get; } | Bu düğümün mutlak temel URI'sını alır; uygulama mutlak bir URI elde edemezse null döner. |
| [ChildElements](../../aspose.finance.xbrl.dom/element/childelements) { get; } | Elemanın alt öğelerini alır. |
| [ChildNodes](../../aspose.finance.xbrl.dom/node/childnodes) { get; } | Alt düğümleri alır. |
| [FirstChild](../../aspose.finance.xbrl.dom/node/firstchild) { get; } | Bu düğümün ilk çocuğunu alır. Böyle bir düğüm yoksa null döner. |
| [HasChildNodes](../../aspose.finance.xbrl.dom/node/haschildnodes) { get; } | Bu düğümün herhangi bir çocuğu olup olmadığını alır. |
| [LastChild](../../aspose.finance.xbrl.dom/node/lastchild) { get; } | Bu düğümün son çocuğunu alır. Böyle bir düğüm yoksa null döner. |
| override [LocalName](../../aspose.finance.xbrl.dom/element/localname) { get; } | Elemanın yerel adını alır. |
| override [NamespaceURI](../../aspose.finance.xbrl.dom/element/namespaceuri) { get; } | Elemanın ad alanı URI'sını alır. |
| [NextSibling](../../aspose.finance.xbrl.dom/node/nextsibling) { get; } | Bu düğümü hemen izleyen düğümü alır. Böyle bir düğüm yoksa null döner. |
| override [NodeName](../../aspose.finance.xbrl.dom/element/nodename) { get; } | Elemanın düğüm adını alır. |
| [NodeType](../../aspose.finance.xbrl.dom/node/nodetype) { get; } | Düğüm tipini alır. |
| virtual [NodeValue](../../aspose.finance.xbrl.dom/node/nodevalue) { get; set; } | Bu düğümün değerini, tipine bağlı olarak alır veya ayarlar. |
| [OwnerDocument](../../aspose.finance.xbrl.dom/node/ownerdocument) { get; } | Bu düğümle ilişkili belge nesnesini alır. |
| [ParentElement](../../aspose.finance.xbrl.dom/element/parentelement) { get; } | Elemanın üst öğesini alır. |
| [ParentNode](../../aspose.finance.xbrl.dom/node/parentnode) { get; } | Üst düğümü alır. |
| override [Prefix](../../aspose.finance.xbrl.dom/element/prefix) { get; } | Elemanın ön ekini alır. |
| [PreviousSibling](../../aspose.finance.xbrl.dom/node/previoussibling) { get; } | Bu düğümden hemen önce gelen düğümü alır. Böyle bir düğüm yoksa, bu null döndürür. |
| override [TextContent](../../aspose.finance.xbrl.dom/element/textcontent) { get; set; } | Elemanın metin içeriğini alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [AppendChild](../../aspose.finance.xbrl.dom/node/appendchild)(Node) | newChild düğümünü bu düğümün çocuk listesine sonuna ekler. |
| [GetAttribute](../../aspose.finance.xbrl.dom/element/getattribute)(string) | Adına göre bir öznitelik değerini alır. |
| [GetAttributeNS](../../aspose.finance.xbrl.dom/element/getattributens)(string, string) | Yerel ad ve ad alanı URI'sine göre bir öznitelik değerini alır. |
| [HasAttribute](../../aspose.finance.xbrl.dom/element/hasattribute)(string) | Bu öğede verilen ada sahip bir öznitelik belirtilmişse veya varsayılan bir değeri varsa true, aksi takdirde false döndürür. |
| [HasAttributeNS](../../aspose.finance.xbrl.dom/element/hasattributens)(string, string) | Bu öğede verilen yerel ada ve ad alanı URI'sine sahip bir öznitelik belirtilmişse veya varsayılan bir değeri varsa true, aksi takdirde false döndürür. |
| [RemoveAttribute](../../aspose.finance.xbrl.dom/element/removeattribute)(string) | Adına göre bir özniteliği kaldırır. |
| [RemoveAttributeNS](../../aspose.finance.xbrl.dom/element/removeattributens)(string, string) | Yerel ada ve ad alanı URI'sine göre bir özniteliği kaldırır. |
| [RemoveChild](../../aspose.finance.xbrl.dom/node/removechild)(Node) | old child tarafından gösterilen çocuk düğümünü çocuk listesinden kaldırır. |
| [ReplaceChild](../../aspose.finance.xbrl.dom/node/replacechild)(Node, Node) | Çocuk listesindeki eski çocuk düğümünü (old child) yeni çocuk (new child) ile değiştirir ve eski çocuk düğümünü döndürür. |
| [SetAttribute](../../aspose.finance.xbrl.dom/element/setattribute)(string, string) | Yeni bir öznitelik ekler. Eğer aynı ada sahip bir öznitelik öğede zaten varsa, değeri değer parametresinin değeriyle değiştirilir. |
| [SetAttributeNS](../../aspose.finance.xbrl.dom/element/setattributens)(string, string, string) | Yeni bir öznitelik ekler. Eğer aynı yerel ada ve ad alanı URI'sine sahip bir öznitelik öğede zaten varsa, önek qualifiedName'in önek kısmı olarak değiştirilir ve değeri değer parametresinin değeriyle değiştirilir. |

### Ayrıca Bakınız

* class [XbrlLinkbaseElement](../xbrllinkbaseelement)
* namespace [Aspose.Finance.Xbrl.Dom.XbrlLinkbase](../../aspose.finance.xbrl.dom.xbrllinkbase)
* assembly [Aspose.Finance](../../)

<!-- DÜZENLEMEYİN: xmldocmd tarafından oluşturuldu Aspose.Finance.dll için -->
